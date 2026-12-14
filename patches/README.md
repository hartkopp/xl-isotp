# CAN-Patches für can-next mit CAN_ISOTP-Aufteilung und CAN XL

Die Patches wenden per `git am` auf den CAN-Code dieses Repositorys an
(`main`, "Add the CAN related documentation" auf "Update to Linux 7.4-rc4+
CAN code", Mainline `9437ee8b6cf6`). Die Patches 1 bis 7 der Serie v7
(RTNL-Stalls, CAN_ISOTP- und netlink-Fixes) sind über den net-Tree in
Mainline angekommen und hier nicht mehr enthalten.

Die Patches 1 bis 24 entsprechen `75_net_next_v3` (Stand nach den Reviews
von v7, verschickt als "[PATCH can-next v8 00/24]"; die Timeouts
N_As/N_Ar, N_Bs und N_Cr starten mit dem lokalen Echo). Die Spalte "v4"
nennt die Nummer des Patches in "[PATCH can-next v4 00/23]". Die Patches
25 bis 30 teilen CAN_ISOTP auf und ergänzen CAN XL.

v8: <https://lore.kernel.org/linux-can/20261208-getsockopt-memcg-isotp-v8-0-9048c0f3919d@hartkopp.net/>

Pull-Request "[PATCH 0/33] pull-request: can-next 2026-12-10" (Tag
`linux-can-next-for-7.5-20261210`) mit den Patches 1 bis 24 als Patches
10 bis 33, Code identisch mit v8:
<https://lore.kernel.org/all/20261210093211.3771009-1-mkl@pengutronix.de/>
Die Patches 25 bis 30 sind nicht enthalten.

v7: <https://lore.kernel.org/linux-can/20261207-getsockopt-memcg-isotp-v7-0-7f0eff3b5354@hartkopp.net/>

v6: <https://lore.kernel.org/linux-can/20261205-getsockopt-memcg-isotp-v6-0-9d42c52a90df@hartkopp.net/>

## Änderungen gegenüber v7

Die Nummerierung entspricht "[PATCH can-next v7 00/24]". Geändert nach den
Reviews von v7 (Sashiko und netdev-Bot):

- **Patch 8** setzt die skb uid des FC nicht mehr, sie steht wieder in
  Patch 9. Die Begründung aus v7 war falsch: `can_rcv()`, `canfd_rcv()`
  und `canxl_rcv()` geben jedem empfangenen Frame (auch dem lokalen Echo)
  eine uid ungleich 0, ein FC-Echo kann also nie auf `cfecho == 0` passen.
  Der Absatz in der Message ist entfernt.
- **Patch 8** setzt `cfecho` in `isotp_sendmsg()` nur noch an einer Stelle
  nach der Unterscheidung SF/FF/CF, und der Fehlerpfad von `can_send()`
  springt nach `err_event_drop` (bisher identischer Code). Die Kommentare
  in `isotp_rcv_fc()` und `isotp_send_cframe()` sind angepasst.
- **Patch 9** setzt wieder die skb uid des FC. Der Kommentar in
  `isotp_bind()` lautet "no SF/FF/CF or FC echo skb in flight".
- **Patch 18**: Die Message nennt auch die Fehlermeldung der
  Timeout-Handler und den Neustart des Echo-Timeouts im txfrtimer-Handler.
- **Patch 19** prüft die rx CAN-ID erst unter `conf_lock`, zusammen mit
  der Prüfung auf gleiche CAN-IDs. Ein gleichzeitiges `setsockopt()` kann
  die Broadcast-Flags bis zum Binden ändern.

## Patches 1 bis 3: Rest der bisherigen Serie

| # | Patch | v4 |
|---|---|---|
| 1 | can: raw: read socket options under conf_lock in raw_getsockopt() | 1 |
| 2 | can: isotp: read socket options under conf_lock in isotp_getsockopt() | 2 |
| 3 | can: enable memcg accounting for user triggered allocations | 3 |

- **Patch 1 und 2** lesen die Optionswerte unter `conf_lock` in eine lokale
  Variable und kopieren sie erst nach `mutex_unlock()` in den User-Space.
- **Patch 3** rechnet die von unprivilegierten Benutzern auslösbaren
  CAN-Allokationen der memcg des Prozesses an.

## Patch 4: Fix mit Fixes-Tag

| # | Patch | v4 |
|---|---|---|
| 4 | can: isotp: do not send FC.OVFLW in listen mode | 4 |

Ein Socket im Listen-Mode sendete bei einem FF über `max_pdu_size` einen
FC.OVFLW und brach damit die Übertragung zwischen anderen Knoten ab. Das
betrifft eine korrekte Konfiguration, daher `Fixes: e057dd3fc20f` und
`Cc: stable`. Der Patch wendet auch auf net bzw. Mainline an.

## Patches 5 bis 16: Socket-Optionen, Timing und Empfangspfad (ohne Fixes-Tag)

| # | Patch | v4 |
|---|---|---|
| 5 | can: isotp: check the CAN_ISOTP_OPTS values before applying them | 5 |
| 6 | can: isotp: add the frame transmission time to the CF broadcast gap | 6 |
| 7 | can: isotp: limit the frame transmission time to the N_As/N_Ar timeout | 7 (umgebaut) |
| 8 | can: isotp: add N_As timeout monitoring for SF/FF/CF | 8 (ersetzt) |
| 9 | can: isotp: add N_Ar timeout monitoring for FC | neu |
| 10 | can: isotp: check the CAN FD tx_flags in CAN_ISOTP_LL_OPTS | 9 |
| 11 | can: isotp: reject reserved STmin values in CAN_ISOTP_RECV_FC | 10 |
| 12 | can: isotp: ignore CAN_ISOTP_CHK_PAD_DATA without CAN_ISOTP_RX_PADDING | 11 |
| 13 | can: isotp: drop frames without N_PCI | 12 |
| 14 | can: isotp: drop FF frames with invalid length extension | 13 |
| 15 | can: isotp: check the minimum FF_DL | 14 |
| 16 | can: isotp: check the data length of the last CF | 15 |

- **Patch 5** prüft `CAN_ISOTP_OPTS` vor dem Kopieren nach `so->opt`; ein
  abgelehnter Aufruf lässt alle Optionen unverändert.
- **Patch 6** addiert `frame_txtime` im CF-Broadcast-Modus auch mit
  `CAN_ISOTP_FORCE_TXSTMIN` auf den CF-Abstand (wie mit Flow Control) und
  korrigiert in `iso15765-2.rst` die Einheit der Werte von
  `CAN_ISOTP_TX_STMIN`/`CAN_ISOTP_RX_STMIN` (Nanosekunden, ohne Fixes-Tag,
  da `isotp.h` immer Nanosekunden dokumentiert hat).
- **Patch 7** begrenzt `frame_txtime` auf den N_As/N_Ar-Timeout von 1 s
  aus ISO 15765-2 (bewusste Verschärfung der uAPI, `-EINVAL`, dokumentiert
  in `isotp.h` und `iso15765-2.rst`). Größere CF-Abstände gehen über
  `CAN_ISOTP_TX_STMIN` mit `CAN_ISOTP_FORCE_TXSTMIN`.
- **Patch 8** überwacht die Übertragung aller SF, FF und CF über das lokale
  Echo mit dem N_As-Timeout von 1 s (bisher Echo-Timeout 2 s, der FF mit
  Flow Control war gar nicht überwacht). Der FC-Timeout (N_Bs) startet mit
  dem Echo des FF; ein FC vor dem Echo bestätigt den FF ebenfalls.
  `ISOTP_TIMEOUT` ersetzt `ISOTP_FC_TIMEOUT` und `ISOTP_ECHO_TIMEOUT`,
  `ECOMM` für den Echo-Timeout ist dokumentiert.
- **Patch 9** überwacht die Übertragung des FC über das lokale Echo mit dem
  N_Ar-Timeout von 1 s (`fcecho` mit der skb uid des FC, nur in
  `ISOTP_WAIT_DATA` ausgewertet). Der CF-Timeout (N_Cr) startet mit dem
  Echo des FC. `frame_txtime` wirkt danach nur noch als Verlängerung von
  STmin im CF-Abstand.
- **Patch 10** lässt bei CAN FD nur `CANFD_BRS` und `CANFD_FDF` in
  `tx_flags` zu (bewusste Verschärfung der uAPI) und setzt `CANFD_FDF` für
  CAN FD immer, sodass `getsockopt()` die Flags der erzeugten Frames
  liefert. Dokumentiert in `isotp.h` und `iso15765-2.rst`.
- **Patch 11** lehnt reservierte STmin-Werte in `CAN_ISOTP_RECV_FC` ab
  (bewusste Verschärfung der uAPI; FC-Frames mit reservierten Werten für
  Tests gehen über CAN_RAW). Der Remark in `isotp.h` und die Doku sind
  angepasst, in `iso15765-2.rst` ist zusätzlich der Name von
  `struct can_isotp_fc_options` korrigiert.
- **Patch 12** ignoriert `CAN_ISOTP_CHK_PAD_DATA` ohne
  `CAN_ISOTP_RX_PADDING` beim Empfang wie dokumentiert. Bisher verwarf
  `check_pad()` in diesem Fall (ohne `CHK_PAD_LEN`) jeden Frame.
- **Patch 13 bis 16** legen fest, was ein gültiges N_PDU ist: kein Lesen
  jenseits von CAN_DL (nur die Prüfung, ob AE und N_PCI im Frame
  enthalten sind), keine FC-Antwort auf ungültige FFs (Längenerweiterung,
  FF_DLmin), korrekte Nutzlast des letzten CF. Ein ungültiger SF/FF beendet
  einen laufenden Empfang wie bisher.

Keiner der Patches 5 bis 16 hat einen Fixes-Tag: sie betreffen nur
ungültige Konfigurationen oder Frames, verschärfen die uAPI oder setzen
die Timeouts nach ISO 15765-2 um. Die Commit-Messages begründen das
jeweils.

## Patches 17 bis 24: Aufräum-Patches

| # | Patch | v4 |
|---|---|---|
| 17 | can: isotp: drop inline keyword, let the compiler decide | 16 |
| 18 | can: isotp: rename rx_lock as it has become state machine lock | 17 |
| 19 | can: isotp: introduce isotp_invalid_canid() to verify proper CAN-IDs | 18 |
| 20 | can: isotp: rename variable for the required content length | 19 |
| 21 | can: isotp: rename checkpad functions returning bool values | 20 |
| 22 | can: isotp: change return type of functions to void | 21 |
| 23 | can: isotp: rename pointer in isotp_rcv() prototype | 22 |
| 24 | can: isotp: introduce CAN_ISOTP_MIN_TX_DL | 23 |

- **Patch 18** aktualisiert zusätzlich den Locking-Kommentar in
  `isotp_rcv()` (`sm_lock` gegenüber `isotp_sendmsg()`, `isotp_rcv_echo()`
  und dem tx-Shutdown in `isotp_release()`).
- **Patch 19** prüft zusätzlich die rx CAN-ID erst unter `conf_lock`.
- **Patch 22** entfernt das abschließende `return` in den void-Funktionen.
- **Patch 24** nutzt `CAN_ISOTP_MIN_TX_DL` nur für Prüfungen von TX_DL- bzw.
  LL_DL-Werten; die CAN_DL eines Frames wird weiter mit `CAN_MAX_DLEN`
  geprüft. Das Define steht in `isotp.h` in einem eigenen Block vor den
  Defaults.

## Patches 25 bis 30: CAN_ISOTP-Aufteilung und CAN XL

| # | Patch | bisher (`split_v3` auf v4) |
|---|---|---|
| 25 | can: isotp: move isotp.c into in separate directory | 24 |
| 26 | can: isotp: move common definitions to separate header file | 25 |
| 27 | can: isotp: split isotp code | 26 |
| 28 | can: isotp: rework CAN frame structure access for CAN XL | 27 |
| 29 | can: isotp: add CAN XL protocol extension support | 28 |
| 30 | can: isotp: add official support for 1-to-n multicast mode | 29 |

- **Patch 25** verschiebt `net/can/isotp.c` nach `net/can/isotp/isotp.c`
  mit eigenem Makefile.
- **Patch 26** verschiebt Defines, `enum` und Strukturen nach
  `isotp_defines.h`.
- **Patch 27** teilt den Code in `isotp.c` (Socket-API), `protocolrx.c`,
  `protocoltx.c` und `hrtimer.c` mit `isotp_protocol.h` und
  `isotp_hrtimer.h` auf.
- **Patch 28** greift über Datenzeiger und Datenlänge statt über
  `struct canfd_frame` auf die CAN-Frames zu und führt Hilfsfunktionen für
  Frame-Header und PCI ein.
- **Patch 29** ergänzt die Socket-Option `CAN_ISOTP_XL_OPTS`, die
  CAN-XL-Frame-Header, die SF-Längenkodierung für CAN XL, die Kapselung
  der XL-N_PDUs in SDT 9 und der CC/FD-N_PDUs in den SDTs 6/7 und
  beschreibt `CAN_ISOTP_XL_OPTS` in `iso15765-2.rst`.
- **Patch 30** führt den N_PCI-Typ Multicast First Frame (MF) mit
  `CAN_ISOTP_MF_BROADCAST` ein und beschreibt das Flag in `iso15765-2.rst`.

Gegenüber `split_v3` auf dem Stand von v4 sind die neuen Patches 7 bis 9
in die Patches 25 bis 30 übernommen:

- Patch 26 verschiebt `ISOTP_TIMEOUT` (1 s, N_As/N_Ar/N_Bs/N_Cr) und
  `fcecho` in `struct isotp_sock` nach `isotp_defines.h`.
- Patch 27 übernimmt die Funktionen aus dem `isotp.c` nach Patch 24, also
  mit der Überwachung von N_As (Echo von SF, FF und CF) und N_Ar (Echo
  des FC) mit 1 s, dem Start von N_Bs mit dem Echo des FF und von N_Cr mit
  dem Echo des FC (`protocoltx.c`: `isotp_send_fc()`, `isotp_rcv_echo()`,
  `isotp_sendmsg()`; `protocolrx.c`: `isotp_rcv_fc()`; `hrtimer.c`:
  `isotp_txfr_timer_handler()`).
- Patch 28 bis 30 sind entsprechend angepasst; ihre Commit-Messages sind
  unverändert. Die Doku-Änderungen aus Patch 29/30 wenden ohne Konflikte
  auf die neue Doku zu `frame_txtime` an.

Die Änderungen gegenüber v7 an den Patches 8, 9 und 19 sind ebenso in
Patch 27 übernommen (`protocoltx.c`: `isotp_sendmsg()`,
`isotp_send_cframe()`; `protocolrx.c`: `isotp_rcv_fc()`; `isotp.c`:
`isotp_bind()`). Die Patches 25, 26 und 28 bis 30 sind nur im Kontext
angepasst.

SDT 9 ist nach der Vereinfachung in den ISO 15765-2-Folien (Stand
2026-12-11) nur noch für XL-N_PDUs vorgesehen, CC/FD-N_PDUs werden über
die Tunnel-SDTs 6/7 übertragen. Patch 29 ist dafür angepasst:

- `isotp_bind()` lehnt SDT 9 mit einer FD-N_PDU (`CANFD_MTU`) oder mit
  einem der Padding-Flags (`TX_PADDING`, `RX_PADDING`, `CHK_PAD_LEN`,
  `CHK_PAD_DATA`) ab. Die bisherige Prüfung von `TX_PADDING` bei
  TX_DL > 8 entfällt, sie konnte nur bei SDT 9 greifen.
- `padlen()` nimmt und liefert `unsigned int` statt `u8`, da die XL-Längen
  über 255 liegen können. Die Prüfungen auf `CANFD_MAX_DLEN` vor
  `padlen()` in `isotp_bind()` und `isotp_check_frame_head()` entfallen.
- Die Doku beschreibt die N_PDU-Art und das Padding direkt bei den SDTs.
- In der Commit-Message lauten die Punkte zur SF-Längenkodierung und zu den
  SDTs jetzt "extend SF length encoding for CAN XL", "support CAN XL
  encapsulation for XL N_PDUs in CAN CiA SDT 9" und "support CAN XL
  encapsulation for CC/FD N_PDUs in CAN CiA SDTs 6/7". Die übrigen
  Commit-Messages der Patches 25 bis 30 sind unverändert.

Weiterhin gilt aus den früheren Ständen:

- SF/FF beenden einen laufenden Empfang vor ihren Prüfungen, wie in
  Mainline.
- Patch 30 setzt den Broadcast-Abstand auch für `CAN_ISOTP_MF_BROADCAST`
  aus `frame_txtime` plus `CAN_ISOTP_TX_STMIN` (mit
  `CAN_ISOTP_FORCE_TXSTMIN`) zusammen.
- `CAN_ISOTP_MIN_TX_DL` steht auch in Patch 28 und 29 nur bei Prüfungen von
  TX_DL- bzw. LL_DL-Werten (z. B. TX_DL 8 für SDT 6, Mindestlänge des FF,
  FF_DLmin). Prüfungen der CAN_DL eines Frames (Pflicht-Padding bei CAN FD,
  LL_DL aus einem FD-FF, gepolstertes FC) nutzen `CAN_MAX_DLEN`.
- `CANFD_FDF` in `ll.tx_flags` gelangt nur in CAN-FD-Frames; für SDT 7
  wird nur `CANFD_BRS` ausgewertet.

Die Festlegungen für CAN XL:

- Das SDT legt die N_PDU-Art fest: SDT 6 CC-N_PDU (`CAN_MTU`, TX_DL = 8,
  optionales Padding), SDT 7 FD-N_PDU (`CANFD_MTU`, FD-TX_DL, Padding wie
  bei CAN FD) und SDT 9 XL-N_PDU (`CAN_MTU`, TX_DL 8 bis 2048, kein
  Padding, keine Padding-Prüfungen).
- Beim Empfang dekodiert eine FD-N_PDU einen SF mit CAN_DL > 8 nur mit dem
  FD-Escape (N_PCI `0x00`), eine XL-N_PDU nur mit dem XL-SF-Flag
  (`0x08 | SF_DL >> 8`). FD-N_PDUs (SDT 7) müssen eine gültige FD-Länge
  haben.
- Der Empfang einer XL-N_PDU prüft nur, ob die Daten im Frame enthalten
  sind, nicht die genaue Frame-Länge.
- Der wirksame TX_DL wird in `isotp_bind()` gesetzt (XL-Modus:
  `CAN_ISOTP_XL_OPTS`, sonst `CAN_ISOTP_LL_OPTS`); im XL-Modus prüft
  `isotp_bind()` die MTU gegen `CANXL_HDR_SIZE` + TX_DL (mindestens
  `CANXL_MIN_MTU`).
- `struct can_isotp_xl_options` hat drei reservierte Bytes (`__res[3]`),
  die 0 sein müssen.

## Prüfung

- Die Patches 1 bis 30 wenden per `git am` auf `main` an; checkpatch meldet
  nur die unbekannte Commit-ID im Fixes-Tag von Patch 4 und die
  MAINTAINERS-Hinweise bei den Dateiverschiebungen in Patch 25 bis 27.
- Übersetzt und zur Laufzeit getestet (v8 mit der Anpassung von Patch 29
  für SDT 9): Funktionstests can-tests `functest/isotp` (Branch
  `isotp_ft`, d2f2b69) mit 418 Tests alle bestanden, einschließlich der
  Grenztests für N_As/N_Ar, N_Bs und N_Cr
  mit tbf, nur die beiden bekannten netem-FINDINGs (TIM-ECHO-006/007,
  Ursache `skb_orphan_partial()` in net/core).
- Client/Server-Test can-tests `isotp-client`/`isotp-server` (Branch
  `master`, f6afe5a) auf vcan mit demselben Kernel: alle 118 Testfälle
  (CC und FD nativ, CC in SDT 6, FD in SDT 7, XL in SDT 9, je 15 Längen
  bis 4097 Byte) und alle Flow-Control-Testfälle (`-f`: BS, STmin,
  FORCE_TXSTMIN, reservierte STmin) bestanden. Die Auswertung der
  candumps zeigt korrekte Frame-Formate, XL-Header, Längen, Padding und
  STmin-Abstände.
