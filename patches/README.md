# CAN-Patches für can-next mit CAN_ISOTP-Aufteilung und CAN XL

Die Patches wenden per `git am` auf den CAN-Code dieses Repositorys an
(`main`, "Add the CAN related documentation" auf "Update to Linux 7.4-rc4+
CAN code", Mainline `9437ee8b6cf6`). Die Patches 1 bis 7 der Serie v7
(RTNL-Stalls, CAN_ISOTP- und netlink-Fixes) sind über den net-Tree in
Mainline angekommen und hier nicht mehr enthalten.

Die Patches 1 bis 23 entsprechen `75_net_next_v3`, also der als
"[PATCH can-next v3 00/23]" verschickten Serie. Die Spalte "v2" nennt die
Nummer des Patches in "[PATCH can-next v2 00/22]". Die Patches 24 bis 29
teilen CAN_ISOTP auf und ergänzen CAN XL.

## Patches 1 bis 3: Rest der bisherigen Serie

| # | Patch | v2 |
|---|---|---|
| 1 | can: raw: read socket options under conf_lock in raw_getsockopt() | 1 |
| 2 | can: isotp: read socket options under conf_lock in isotp_getsockopt() | 2 |
| 3 | can: enable memcg accounting for user triggered allocations | 3 |

- **Patch 1 und 2** lesen die Optionswerte unter `conf_lock` in eine lokale
  Variable und kopieren sie erst nach `mutex_unlock()` in den User-Space.
- **Patch 3** rechnet die von unprivilegierten Benutzern auslösbaren
  CAN-Allokationen der memcg des Prozesses an.

## Patch 4: Fix mit Fixes-Tag

| # | Patch | v2 |
|---|---|---|
| 4 | can: isotp: do not send FC.OVFLW in listen mode | 4 |

Ein Socket im Listen-Mode sendete bei einem FF über `max_pdu_size` einen
FC.OVFLW und brach damit die Übertragung zwischen anderen Knoten ab. Das
betrifft eine korrekte Konfiguration, daher `Fixes: e057dd3fc20f` und
`Cc: stable`. Der Patch wendet auch auf net bzw. Mainline an.

## Patches 5 bis 15: Socket-Optionen, Timing und Empfangspfad (ohne Fixes-Tag)

| # | Patch | v2 |
|---|---|---|
| 5 | can: isotp: check the CAN_ISOTP_OPTS values before applying them | 5 |
| 6 | can: isotp: add the frame transmission time to the CF broadcast gap | 6 |
| 7 | can: isotp: add the frame transmission time to the protocol timeouts | 7 |
| 8 | can: isotp: use the N_As timeout for the local echo | neu |
| 9 | can: isotp: check the CAN FD tx_flags in CAN_ISOTP_LL_OPTS | 8 |
| 10 | can: isotp: reject reserved STmin values in CAN_ISOTP_RECV_FC | 9 |
| 11 | can: isotp: ignore CAN_ISOTP_CHK_PAD_DATA without CAN_ISOTP_RX_PADDING | 10 |
| 12 | can: isotp: drop frames without N_PCI | 11 |
| 13 | can: isotp: drop FF frames with invalid length extension | 12 |
| 14 | can: isotp: check the minimum FF_DL | 13 |
| 15 | can: isotp: check the data length of the last CF | 14 |

- **Patch 5** prüft `CAN_ISOTP_OPTS` vor dem Kopieren nach `so->opt`; ein
  abgelehnter Aufruf lässt alle Optionen unverändert.
- **Patch 6** addiert `frame_txtime` (N_As) im CF-Broadcast-Modus auch mit
  `CAN_ISOTP_FORCE_TXSTMIN` auf den CF-Abstand (N_As + N_Cs wie mit Flow
  Control) und korrigiert in `iso15765-2.rst` die Einheit der Werte von
  `CAN_ISOTP_TX_STMIN`/`CAN_ISOTP_RX_STMIN` (Nanosekunden, ohne Fixes-Tag,
  da `isotp.h` immer Nanosekunden dokumentiert hat).
- **Patch 7** addiert `frame_txtime` auf alle Timeouts, die mit dem Senden
  eines CAN-Frames starten (FC-Timeout nach dem FF, rx-Timeout nach dem FC,
  Echo-Timeouts für SF/FF und CF), und begrenzt den Wert auf den
  N_As/N_Ar-Timeout von 1 s aus ISO 15765-2 (`-EINVAL`, dokumentiert in
  `isotp.h` und `iso15765-2.rst`). Größere CF-Abstände gehen über
  `CAN_ISOTP_TX_STMIN` mit `CAN_ISOTP_FORCE_TXSTMIN`.
- **Patch 8** (neu) nutzt den N_As-Timeout von 1 s auch für das lokale Echo
  (bisher 2 s) und ersetzt `ISOTP_FC_TIMEOUT` und `ISOTP_ECHO_TIMEOUT`
  durch `ISOTP_TIMEOUT`. Ein nicht sendbarer CAN-Frame (z. B. fehlendes
  ACK) wird nach 1 s mit `ECOMM` gemeldet; `ECOMM` für den Echo-Timeout ist
  in `isotp.c` und `iso15765-2.rst` dokumentiert.
- **Patch 9** lässt bei CAN FD nur `CANFD_BRS` und `CANFD_FDF` in
  `tx_flags` zu (bewusste Verschärfung der uAPI) und setzt `CANFD_FDF` für
  CAN FD immer, sodass `getsockopt()` die Flags der erzeugten Frames
  liefert. Dokumentiert in `isotp.h` und `iso15765-2.rst`.
- **Patch 10** lehnt reservierte STmin-Werte in `CAN_ISOTP_RECV_FC` ab
  (bewusste Verschärfung der uAPI; FC-Frames mit reservierten Werten für
  Tests gehen über CAN_RAW). Der Remark in `isotp.h` und die Doku sind
  angepasst, in `iso15765-2.rst` ist zusätzlich der Name von
  `struct can_isotp_fc_options` korrigiert.
- **Patch 11** ignoriert `CAN_ISOTP_CHK_PAD_DATA` ohne
  `CAN_ISOTP_RX_PADDING` beim Empfang wie dokumentiert. Bisher verwarf
  `check_pad()` in diesem Fall (ohne `CHK_PAD_LEN`) jeden Frame.
- **Patch 12 bis 15** legen fest, was ein gültiges N_PDU ist: kein Lesen
  jenseits von CAN_DL (nur die Prüfung, ob AE und N_PCI im Frame
  enthalten sind), keine FC-Antwort auf ungültige FFs (Längenerweiterung,
  FF_DLmin), korrekte Nutzlast des letzten CF. Ein ungültiger SF/FF beendet
  einen laufenden Empfang wie bisher.

Keiner der Patches 5 bis 15 hat einen Fixes-Tag: sie betreffen nur
ungültige Konfigurationen oder Frames, verschärfen die uAPI oder passen die
Timeouts an. Die Commit-Messages begründen das jeweils.

## Patches 16 bis 23: Aufräum-Patches

| # | Patch | v2 |
|---|---|---|
| 16 | can: isotp: drop inline keyword, let the compiler decide | 15 |
| 17 | can: isotp: rename rx_lock as it has become state machine lock | 16 |
| 18 | can: isotp: introduce isotp_invalid_canid() to verify proper CAN-IDs | 17 |
| 19 | can: isotp: rename variable for the required content length | 18 |
| 20 | can: isotp: rename checkpad functions returning bool values | 19 |
| 21 | can: isotp: change return type of functions to void | 20 |
| 22 | can: isotp: rename pointer in isotp_rcv() prototype | 21 |
| 23 | can: isotp: introduce CAN_ISOTP_MIN_TX_DL | 22 |

- **Patch 17** aktualisiert zusätzlich den Locking-Kommentar in
  `isotp_rcv()` (`sm_lock` gegenüber `isotp_sendmsg()`, `isotp_rcv_echo()`
  und dem tx-Shutdown in `isotp_release()`).
- **Patch 21** entfernt das abschließende `return` in den void-Funktionen.
- **Patch 23** nutzt `CAN_ISOTP_MIN_TX_DL` nur für Prüfungen von TX_DL- bzw.
  LL_DL-Werten; die CAN_DL eines Frames wird weiter mit `CAN_MAX_DLEN`
  geprüft. Das Define steht in `isotp.h` in einem eigenen Block vor den
  Defaults.

## Patches 24 bis 29: CAN_ISOTP-Aufteilung und CAN XL

| # | Patch | bisher (`split_v3` auf v2) |
|---|---|---|
| 24 | can: isotp: move isotp.c into in separate directory | 23 |
| 25 | can: isotp: move common definitions to separate header file | 24 |
| 26 | can: isotp: split isotp code | 25 |
| 27 | can: isotp: rework CAN frame structure access for CAN XL | 26 |
| 28 | can: isotp: add CAN XL protocol extension support | 27 |
| 29 | can: isotp: add official support for 1-to-n multicast mode | 28 |

- **Patch 24** verschiebt `net/can/isotp.c` nach `net/can/isotp/isotp.c`
  mit eigenem Makefile.
- **Patch 25** verschiebt Defines, `enum` und Strukturen nach
  `isotp_defines.h`.
- **Patch 26** teilt den Code in `isotp.c` (Socket-API), `protocolrx.c`,
  `protocoltx.c` und `hrtimer.c` mit `isotp_protocol.h` und
  `isotp_hrtimer.h` auf.
- **Patch 27** greift über Datenzeiger und Datenlänge statt über
  `struct canfd_frame` auf die CAN-Frames zu und führt Hilfsfunktionen für
  Frame-Header und PCI ein.
- **Patch 28** ergänzt die Socket-Option `CAN_ISOTP_XL_OPTS`, die
  CAN-XL-Frame-Header, die SF-Längenkodierung für CAN XL und die Kapselung
  der CiA SDTs 6/7/9 und beschreibt `CAN_ISOTP_XL_OPTS` in `iso15765-2.rst`.
- **Patch 29** führt den N_PCI-Typ Multicast First Frame (MF) mit
  `CAN_ISOTP_MF_BROADCAST` ein und beschreibt das Flag in `iso15765-2.rst`.

Gegenüber `split_v3` auf dem Stand von v2 sind die Änderungen von v3 in
die Patches 24 bis 29 übernommen:

- Patch 25 verschiebt `ISOTP_TIMEOUT` (1 s, N_As/N_Bs/N_Cr) statt
  `ISOTP_FC_TIMEOUT`/`ISOTP_ECHO_TIMEOUT` nach `isotp_defines.h`.
- Patch 26 übernimmt die Funktionen aus dem `isotp.c` nach Patch 23, also
  mit `frame_txtime` in allen Timeouts, die mit dem Senden eines CAN-Frames
  starten (auch CF-Echo in `isotp_rcv_fc()`, `isotp_rcv_echo()` und
  `isotp_txfr_timer_handler()`), dem Echo-Timeout von 1 s, `ECOMM` für den
  Echo-Timeout im Kopfkommentar von `protocolrx.c`/`protocoltx.c` und dem
  präzisierten `sm_lock`-Kommentar in `isotp_rcv()`.
- Patch 27 bis 29 sind entsprechend angepasst; ihre Commit-Messages und die
  Doku-Änderungen in Patch 28/29 sind unverändert.

Weiterhin gilt aus den früheren Ständen:

- SF/FF beenden einen laufenden Empfang vor ihren Prüfungen, wie in
  Mainline.
- Patch 29 setzt den Broadcast-Abstand auch für `CAN_ISOTP_MF_BROADCAST`
  aus `frame_txtime` plus `CAN_ISOTP_TX_STMIN` (mit
  `CAN_ISOTP_FORCE_TXSTMIN`) zusammen.
- `CAN_ISOTP_MIN_TX_DL` steht auch in Patch 27 und 28 nur bei Prüfungen von
  TX_DL- bzw. LL_DL-Werten (z. B. TX_DL 8 für SDT 6, Mindestlänge des FF,
  FF_DLmin). Prüfungen der CAN_DL eines Frames (Pflicht-Padding bei CAN FD,
  LL_DL aus einem FD-FF, gepolstertes FC) nutzen `CAN_MAX_DLEN`.
- `CANFD_FDF` in `ll.tx_flags` gelangt nur in CAN-FD-Frames; für SDT 7
  wird nur `CANFD_BRS` ausgewertet.

Die Festlegungen für CAN XL gelten unverändert:

- Die N_PDU-Arten im XL-Modus unterscheiden sich nur über das FD-Flag
  (`ll.mtu`) und das LL_DL: CC-N_PDU (`CAN_MTU`, TX_DL = 8, optionales
  Padding), FD-N_PDU (`CANFD_MTU`, FD-TX_DL, Padding wie bei CAN FD, auch
  mit SDT 9) und XL-N_PDU (`CAN_MTU`, TX_DL > 8, kein Padding).
  `TX_PADDING` mit einer XL-N_PDU lehnt `isotp_bind()` ab.
- Beim Empfang dekodiert eine FD-N_PDU einen SF mit CAN_DL > 8 nur mit dem
  FD-Escape (N_PCI `0x00`), eine XL-N_PDU nur mit dem XL-SF-Flag
  (`0x08 | SF_DL >> 8`). FD-N_PDUs müssen auch mit SDT 9 eine gültige
  FD-Länge haben.
- Die Padding-Prüfungen beim Empfang folgen auch bei XL-N_PDUs den
  CC/FD-Regeln; die optimierte Länge (`CHK_PAD_LEN` ohne `RX_PADDING`) ist
  für XL-N_PDUs nicht definiert. Der Empfang prüft nur, ob die Daten im
  Frame enthalten sind, nicht die genaue Frame-Länge.
- Der wirksame TX_DL wird in `isotp_bind()` gesetzt (XL-Modus:
  `CAN_ISOTP_XL_OPTS`, sonst `CAN_ISOTP_LL_OPTS`); im XL-Modus prüft
  `isotp_bind()` die MTU gegen `CANXL_HDR_SIZE` + TX_DL (mindestens
  `CANXL_MIN_MTU`).
- `struct can_isotp_xl_options` hat drei reservierte Bytes (`__res[3]`),
  die 0 sein müssen.

## Prüfung

- Die Patches 1 bis 29 wenden per `git am` auf `main` an; checkpatch meldet
  nur die unbekannte Commit-ID im Fixes-Tag von Patch 4 und die
  MAINTAINERS-Hinweise bei den Dateiverschiebungen in Patch 24 bis 26.
- Die Patches 1 bis 23 sind übersetzt und getestet (siehe
  `75_net_next_v3`).
- Der Stand mit den Patches 24 bis 29 ist noch nicht übersetzt und nicht
  zur Laufzeit getestet. Der Stand auf v2 hatte mit can-tests
  `functest/isotp` (9ed9bcc) alle 437 Tests bestanden; mit v3 sind die
  Echo-Timeouts von 1 s in can-tests ab bc3d892 zu prüfen (`vcaniso7` mit
  netem delay 1500 ms, `setup_vcan.sh -e`).
