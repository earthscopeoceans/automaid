> **AI-written documentation — non-authoritative.** Verify instrument behavior against the manufacturer's technical correspondence and instrument manual.

# GPS fixes and clock synchronization

MERMAID has two electronic boards with independent clocks and clock drifts.
The pilot board (also called the control board) generates LOG files. The
MERMAID acquisition board generates MER files and timestamps seismic recordings.
Both clocks are synchronized to GPS when the profiler is at the surface.

## Normal surface synchronization sequence

1. The pilot board waits for GPS synchronization (ten GPS PPS pulses are
   detected at one pulse per second).
2. The pilot board sends GPS information to the acquisition board.
3. The acquisition board measures and adjusts its sampling frequency using GPS PPS.
4. The acquisition board measures its clock drift relative to GPS, synchronizes
   its clock and records the corresponding GPS position in the MER environment.
5. The acquisition board sends `GPSACK` (its measured clock drift) and `GPSOFF`
   (its measured oscillator frequency) to the pilot board. The pilot board
   timestamps these LOG messages using its clock before its own synchronization.
6. The pilot board waits for the next GPS position, synchronizes its own clock
   and logs that position and its HDOP and VDOP.

## MER and LOG GPS observations

| Observation | MER | LOG |
| --- | --- | --- |
| Associated board synchronization | Acquisition board | Pilot board |
| GPS position epoch | Earlier, acquisition-board synchronization (`GPSINFO DATE`) | Later, synchronized pilot-board timestamp on coordinate message |
| GPS-synchronized position epoch | Yes | Yes |
| GPS position measurement | Latitude and longitude in `GPSINFO` | Latitude and longitude in LOG coordinate message |
| Acquisition-board clock drift | Original measurement (`DRIFT`) | Same measurement relayed in `GPSACK` |
| Acquisition-board oscillator frequency | Original measurement (`CLOCK Hz`) | Same measurement relayed in `GPSOFF` |
| HDOP and VDOP | Unavailable | Associated with the LOG GPS position, when reported |

Both position epochs are GPS-synchronized. Each epoch belongs to its own
latitude and longitude. The two positions may differ because they are acquired
at different times, even though the drift and frequency describe the same
earlier acquisition-board synchronization. HDOP and VDOP describe the later
LOG position only.

The manufacturer gives the following paired example:

| Source | GPS time (UTC) | Latitude | Longitude | HDOP | VDOP | Acquisition-board drift (s) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| MER | 2018-06-28T19:19:31Z | -14.451300 | -179.505267 | | | -0.062805 |
| LOG | 2018-06-28T19:19:41Z | -14.451333 | -179.505267 | 0.630 | 0.940 | -0.062805 |

The corresponding acquisition-board oscillator frequency is 3,686,328 Hz in both records.

## Timing in automaid

Automaid reads each MER GPS epoch from `GPSINFO DATE` and each LOG GPS epoch
from the timestamp of its coordinate message. Both GPS position times retain
their source values. The reported acquisition-board drift is separate metadata
and is used to estimate clock corrections for seismic recording times.

The MER GPS epoch corresponds to the acquisition-board synchronization and the
clock drift measurement. The LOG `GPSACK` timestamp approximates the time of
that synchronization on the as-yet unsynchronized pilot-board clock. The LOG
coordinate timestamp is already synchronized and belongs to the later GPS fix.
Other LOG message timestamps are pilot-board clock readings.

See the [clock timing matrix](clock-timing-matrix.md) for clock-offset signs and
waveform correction, and the [GPS parser](../scripts/gps.py) for source fields.

## Sources

- Manufacturer technical correspondence describing the synchronization sequence
  for all profilers, with a LOG example dated 2024-08-31 and the paired 2018-06-28
  GPS observations above.
- [OSEAN MERMAID user manual, Ref. 452.000.852 v00](/Users/jdsimon/mermaid/manauls/452.000.852_v00.pdf),
  sections 7.3, 9.1 and 9.4.1.
