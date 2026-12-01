# CAN-Patches für can-next: memcg, CAN_ISOTP-Fixes und Aufräum-Patches

Die Patches wenden per `git am` auf den CAN-Code dieses Repositorys an
(`main`, "Add the CAN related documentation" auf "Update to Linux 7.4-rc4+
CAN code", Mainline `9437ee8b6cf6`). Die Patches 1 bis 7 der Serie v7
(RTNL-Stalls, CAN_ISOTP- und netlink-Fixes) sind über den net-Tree in
Mainline angekommen und hier nicht mehr enthalten.

Der Stand entspricht `75_can_next` und wurde als "[PATCH can-next v4
00/23]" verschickt. Gegenüber v3 ändern sich nach dem Sashiko-Review nur
die Commit-Messages der Patches 3, 11 und 14, der Code ist unverändert.
Die Spalte "v2" nennt die Nummer des Patches in "[PATCH can-next v2
00/22]".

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

## Prüfung

- Die Patches 1 bis 23 wenden per `git am` auf `main` an; checkpatch meldet
  nur die unbekannte Commit-ID im Fixes-Tag von Patch 4.
- `build_series` (jeder Patch einzeln, x86_64) ohne Fehler und Warnungen.
- Funktionstests can-tests `functest/isotp` (Branch `isotp_ft`, bc3d892,
  `vcaniso7` mit netem delay 1500 ms): alle CC- und CAN FD-Tests
  bestanden, einschließlich der Echo-Timeouts von 1 s, nur die beiden
  bekannten netem-FINDINGs (TIM-ECHO-006/007, Ursache
  `skb_orphan_partial()` in net/core). Die XL- und MF-Broadcast-Tests
  schlagen erwartungsgemäß fehl, da diese Funktionen erst in `split_v3`
  enthalten sind.
