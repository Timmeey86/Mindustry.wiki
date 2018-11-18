These test cases can be used for the decision about what kind of unit tests should be written / what could be tested manually.

### Simple Ingame Test Cases:

Input | Expected Output
------|----------------
20 Solar Panels (20*0.27 = 5.4 output) + Water Extractor (5.4 usage) | Energy Levels stay stable; nothing ever gets filled
21 Solar Panels (21*0.27 = 5.67 output) + Water Extractor (5.4 usage) | Energy Levels slowly rise
20 Solar Panels (20*0.27 = 5.4 output) + Water Extractor (5.4 usage), then place non-firing Arc Turret (30 capacity) | Extractor gets drained, Arc fills up. When Arc is full, everything is stable but extractor never gets filled.
21 Solar Panels (21*0.27 = 5.67 output) + Water Extractor (5.4 usage), then place non-firing Arc Turret (30 capacity) | Extractor gets drained, Arc fills up. When Arc is full, Extractor and Solar Panels slowly fill

Cases #3 and #4 do not work in v59 but work in current pre-v60 master