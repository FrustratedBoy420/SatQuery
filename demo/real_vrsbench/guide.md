# M1 on genuine imagery — presenter's sheet

Upload each photo in the **Optical** slot and ask its questions exactly
as written. *Gate* marks answers below 0.45, which the system withholds.

## Answered: 18 of 28 questions

These are the questions the system answers correctly and does not
withhold (M1 right, confidence at or above the 0.45 gate). Ask these in a
demo. The 10 not listed are wrong (9) or withheld by the gate (1:
"Which ship is the right-most?" on 10097, right but at 0.40).

Only `08281_0000.png` is in this folder. The other seven photos are
VRSBench validation images; their answers are pre-computed, so upload the
exact files from VRSBench `Images_val/` for them to match.

| Photo | Question | Answer |
|---|---|---|
| 08281_0000.png | How many bridges are visible in the image? | 2 |
| 08281_0000.png | Where is the vehicle located? | Middle-right |
| 08281_0000.png | Is there a body of water present under the bridges? | Yes |
| 09224_0000.png | What is the main structure visible in the image? | Train station |
| 09224_0000.png | Are there any residential areas visible? | Yes |
| 09224_0000.png | Is there greenery visible in the image? | Yes |
| 09054_0000.png | What is the main feature of the image? | Baseball field |
| 09054_0000.png | Is there a fenced area adjacent to the baseball field? | Yes |
| 09054_0000.png | What colors are present on the baseball field? | Green, brown |
| 10097_0000.png | How many ships are visible in the image? | 2 |
| 10097_0000.png | What is the relative position of the smaller ship? | Bottom-right |
| 10097_0000.png | Are both ships docked? | Yes |
| P5789_2244.png | Is the image in color or grayscale? | Grayscale |
| P5789_2244.png | Are there any buildings visible in the image? | Yes |
| P2701_0041.png | Is there a storage tank in the bottom-left part of the image? | Yes |
| P2701_0041.png | Are all storage tanks approximately the same size? | Yes |
| P1390_0083.png | Is the terrain around the runway paved or unpaved? | Unpaved |
| P2645_0002.png | Are there skylights on the building's roof? | Yes |

## 09224_0000.png  ·  M1 right on 3 of 3

| Question | True answer | M1 | Confidence | |
|---|---|---|---|---|
| What is the main structure visible in the image? | Train station | Train station | 0.67 | ✓ |
| Are there any residential areas visible? | Yes | Yes | 0.95 | ✓ |
| Is there greenery visible in the image? | Yes | Yes | 0.94 | ✓ |

## 10097_0000.png  ·  M1 right on 4 of 5

| Question | True answer | M1 | Confidence | |
|---|---|---|---|---|
| How many ships are visible in the image? | 2 | 2 | 0.83 | ✓ |
| Is the top-most ship larger or smaller than the other? | Larger | smaller | 0.75 | ✗ |
| What is the relative position of the smaller ship? | Bottom-right | Bottom-right | 0.54 | ✓ |
| Which ship is the right-most? | The smaller ship | smaller ship | 0.40 · gate | ✓ |
| Are both ships docked? | Yes | Yes | 0.92 | ✓ |

## P1390_0083.png  ·  M1 right on 1 of 3

| Question | True answer | M1 | Confidence | |
|---|---|---|---|---|
| How many planes are visible? | 2 | 4 | 0.61 | ✗ |
| Is the terrain around the runway paved or unpaved? | unpaved | Unpaved | 0.80 | ✓ |
| Are the visible planes positioned on the runway? | No | Yes | 0.84 | ✗ |

## 08281_0000.png  ·  M1 right on 3 of 3

| Question | True answer | M1 | Confidence | |
|---|---|---|---|---|
| How many bridges are visible in the image? | 2 | 2 | 0.74 | ✓ |
| Where is the vehicle located? | Middle-right | Middle-right | 0.53 | ✓ |
| Is there a body of water present under the bridges? | Yes | Yes | 0.97 | ✓ |

## P5789_2244.png  ·  M1 right on 2 of 4

| Question | True answer | M1 | Confidence | |
|---|---|---|---|---|
| Is the image in color or grayscale? | grayscale | grayscale | 0.83 | ✓ |
| How many harbors are visible? | 2 | 1 | 0.77 | ✗ |
| Which object is larger, the bottom-most harbor or the top-most harbor? | bottom-most | bottom-most harbor | 0.70 | ✗ |
| Are there any buildings visible in the image? | Yes | Yes | 0.91 | ✓ |

## 09054_0000.png  ·  M1 right on 3 of 3

| Question | True answer | M1 | Confidence | |
|---|---|---|---|---|
| What is the main feature of the image? | baseball field | baseball field | 0.77 | ✓ |
| Is there a fenced area adjacent to the baseball field? | Yes | Yes | 0.96 | ✓ |
| What colors are present on the baseball field? | green, brown | Green, brown | 0.70 | ✓ |

## P2701_0041.png  ·  M1 right on 2 of 4

| Question | True answer | M1 | Confidence | |
|---|---|---|---|---|
| How many storage tanks are clearly visible? | 5 | 4 | 0.45 · gate | ✗ |
| Where is the storage tank with the smallest identification number located? | top-middle | Top-left | 0.57 | ✗ |
| Is there a storage tank in the bottom-left part of the image? | Yes | Yes | 0.88 | ✓ |
| Are all storage tanks approximately the same size? | Yes | Yes | 0.83 | ✓ |

## P2645_0002.png  ·  M1 right on 1 of 3

| Question | True answer | M1 | Confidence | |
|---|---|---|---|---|
| How many large vehicles are visible at the bottom of the parking area? | 2 | 1 | 0.71 | ✗ |
| What color is the building's roof? | grey | Dark | 0.48 | ✗ |
| Are there skylights on the building's roof? | yes | Yes | 0.97 | ✓ |
