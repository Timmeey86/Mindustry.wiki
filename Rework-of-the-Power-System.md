## Currently planned changes for the new power distribution system:
* Generators distribute power instantly
* Many blocks don't have buffers but consume power instantly
* Direct (instant) consumers which have a production speed adjust their production speed linearly to the supplied power percentage, but will not produce below a configurable threshold (60% by default).
* Generators start at 0 efficiency (except for solar) and get updated once valid inputs are received
* Buffered consumers draw power at a fixed rate per second until full, then stop drawing power.

## Documentation of unchanged, but potentially unclear behavior:
* Any efficiency of 0.5 reflects 100% (also flammability, radiactivity, etc)
* powerProduction is specified for an efficiency of 1.0. This means, a 100% efficient power producer will only produce half of what is specified per tick. 
* The game will display a base power production based on 100% efficiency
* The power rework does not intend to change the balance of the power system