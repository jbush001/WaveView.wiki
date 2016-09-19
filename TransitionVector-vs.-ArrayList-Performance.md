Two implementations are used: one uses the existing TransitionVector, the other ArrayList&lt;Transition&gt;. Loading a test file that contains:

* 721,863,964 bytes
* 27,570,778 total transitions
* 5201 total nets

|  | TransitionVector | ArrayList |
|----|----|----|
| Load Time | 31.574 s | 43.947 s (+40%) |
| Memory Usage | 1276 M | 1852 M (+45%) |
