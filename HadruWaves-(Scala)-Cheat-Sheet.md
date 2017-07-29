## Imports
| Command | Description |
| :---- | :---- |
| `import net.vpc.scholar.hadruwaves.Physics._` | Recommanded Imports |

## Box Modes
| Command | Description |
| :---- | :---- |
| `var modes = boxModes(EEEE, mydomain)` | Rectangular Box with 4 electric borders |
| `val indexes = modes.indexes(N)` | N first modes |
| `val fmn = modes.functions(N)` | N first mode functions |
| `var open=openCircuitBoxSpace(2.2, 1 * CM)` | Open Circuit limits condition at 1 cm and with epsilon_r 2.2|
| `var short=shortCircuitBoxSpace(2.2, 1 * CM)` | Short Circuit limits condition at 1 cm and with epsilon_r 2.2|
| `var mload=matchedLoadBoxSpace(2.2)` |Matched Load Limits condition with epsilon_r 2.2  (infinite dimension)|
| `var ymn= modes.admittance( indexes(i), f, short)` | mode admittance of mode indexes(i) and frequency f and limits condition short|
