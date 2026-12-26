# Peri2Fovea

**From peripheral to foveal vision.** An optimized architecture for object detection, tailored for high performance: it finds tiny objects in very large images, fast enough for live 4K video.

![Three pictures side by side, each as a whole and with a part of it enlarged. The sea from a drone, with swimmers and boats. A sandbank from a plane, with gulls. An airport from above, with aircraft and full car parks. White frames mark where Peri2Fovea looked closer, orange frames what it found.](assets/worlds.jpg)

<sub>Top: the whole picture. White frames: where Peri2Fovea chose to look closer. Bottom: a part of it, enlarged. Orange: what it found. It had not seen any of these pictures before.</sub>

| 124 per second | 37 per second | An eighth of the computation |
| :---: | :---: | :---: |
| 4K images on an RTX 5090, with the largest version | 4K images on a laptop's RTX 2060, with the smallest version | of cutting every image into tiles, at sea and in street scenes, with at least the same accuracy |

## The idea

A swimmer in a 4K picture from a drone is about 40 pixels long, a goose from a survey plane 35, a car in an aerial photograph 15. Shrunk to the 640 pixels that many detectors read, 7, 3 and 2 of them are left. Reading every pixel at full size instead takes many times the computation.

Peri2Fovea does what the eye does: one look at the whole image, then close looks only where they help. The architecture is the same for every kind of picture, only the training differs.

![Two halves side by side. Left, Peri2Fovea with its own close looks finishes 358 pictures in ten seconds, with 58.1 AP and 40 GFLOPs a picture. Right, the same network on regular tiles finishes 100, with 57.4 AP and 317 GFLOPs a picture.](assets/race.webp)

<sub>Ten seconds on a laptop, in real time: the same network, left with the close looks that it chooses, right on regular tiles. An eighth of the computation, and an accuracy that is 0.6 AP higher (95% interval: 0.3 to 1.2).</sub>

## What it has been tested on

| Pictures | What it finds | Data | State |
| :--- | :--- | :--- | :--- |
| **The sea,** from drones | swimmers, boats, buoys, life-saving equipment | [SeaDronesSee](https://github.com/Ben93kie/SeaDronesSee) | **61.2 AP** with 452 GFLOPs, [measured in full](#at-sea-seadronessee) |
| **Birds,** from a plane | geese, ducks and gulls | [Izembek Lagoon](https://lila.science/datasets/izembek-lagoon-waterfowl) | **98.8% found, 96.2% right** with 702 GFLOPs, [measured in full](#birds-from-a-plane-izembek-lagoon) |
| **Birds on open water,** from a plane | sea ducks, gulls and others | [USGS](https://doi.org/10.5066/P9CBZQV1) | **96.6% found, 94.2% right** with 276 GFLOPs, [after 38 pictures](#birds-on-open-water) |
| **Streets** | vehicles, people, traffic signs and lights | [SODA-D](https://shaunyuan22.github.io/SODA/) | **41.7 AP** with 890 GFLOPs, [earlier version](#street-scenes-soda-d) |
| **Cities, harbours, airports,** from above | vehicles, ships, aircraft, storage tanks | [DOTA](https://captain-whu.github.io/DOTA/) | in work, numbers after a fresh run |
| **City streets,** from drones | vehicles and people | [VisDrone](https://github.com/VisDrone/VisDrone-Dataset) | in work, numbers after a fresh run |

## At sea: SeaDronesSee

A public benchmark for search and rescue, and the one on which everything has been measured so far: accuracy, computation and speed.

| Peri2Fovea | Parameters | GFLOPs per image | AP | AP50 | AP75 | FPS at 4K, RTX 5090 | FPS at 4K, laptop with RTX 2060 |
| :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **N** | 4.2M | 40 | 58.1 | 89.6 | 61.9 | **235** | **37** |
| **S** | 11.0M | 144 | 60.7 | 91.3 | 65.8 | **187** | **22** |
| **L** | 32.0M | 452 | 61.2 | 91.4 | 66.6 | **124** | **15** |

There is no M, because the accuracy has already levelled off: from S to L it rises by only 0.5 AP, and an X with 63.4M parameters does not get past 61.0 AP. So we saved the resources for training an M.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/chart_dark.png">
  <img alt="Accuracy against computation on SeaDronesSee. Peri2Fovea reaches 58 to 61 AP with 40 to 452 GFLOPs per image. The same networks on regular tiles need eight times as much for slightly less accuracy, and with one look at the whole image they reach 45 to 55 AP." src="assets/chart_light.png">
</picture>

- **Against regular tiles,** the usual way to find small objects: the same networks need eight times the computation and come out slightly less accurate, by 0.6 AP for N (95% interval: 0.3 to 1.2), 0.5 for S (-0.2 to 0.9) and 0.4 for L (-0.1 to 0.7).
- **Against a single look at the whole image:** the same networks reach 45.5 AP with 17 GFLOPs (N), 51.5 with 62 (S) and 54.7 with 205 (L).
- **Against published results on the same images:** [YOLO26m](https://huggingface.co/dronefreak/seadronessee-yolo26m) has 49.6 AP with 75 GFLOPs. The [winner of the 2022 challenge](https://arxiv.org/abs/2211.13508) has 61.7 AP with about 8,000 GFLOPs (our estimate), 18 times as many as L.
- **Against the [leaderboard](https://macvi.org/leaderboard/airborne/seadronessee/object-detection-v2):** none of the 39 other entries with 57 AP or more states more than 15 images per second (26 December 2026, as given by their authors; most leave a placeholder there).
- **At another sea, with another drone:** in 198 pictures from Tuscany ([MOBDrone](https://doi.org/10.5281/zenodo.5996890)) that it had never seen, L finds 94% of the people outside of boats and all 75 boats, but takes some stones on the sea bed for swimmers. With 50 labelled pictures from there and 21 minutes of training on a laptop, S goes from 1.97 false alarms per picture to 0.17 and still finds 98% of the people.

<details>
<summary><b>A finding about this benchmark: its labels run ahead</b></summary>
<br>

![Four close-ups from the validation images: a swimmer, a jet ski, a buoy and another swimmer. The orange frame, the benchmark's own label, lies beside each of them.](assets/labels.webp)

<sub>The benchmark's own labels on its own validation images, some of the largest shifts. Most are only a few pixels.</sub>

When the drone moves, the labels of SeaDronesSee lie about one video frame ahead of the objects. Its authors [described a drag in the labels](https://arxiv.org/abs/2211.13508) in 2022. That it is one frame along the motion is our finding.

Shifting our boxes by as much lifts Peri2Fovea-L from 61.2 to 65.6 AP on the validation images, without finding a single object more, and makes the boxes less accurate. So we list it under a name of its own, *LabelDrift*, and not as a better detector. An earlier version of it is second on the leaderboard with 63.3 AP (26 December 2026). The entry in first place, TGAR, uses the finding too and credits it.

</details>

## Birds from a plane: Izembek Lagoon

Pictures of 50 megapixels from the count of geese at a lagoon in Alaska. S learned from 5,902 of them, 3,288 with birds. The test: 300 pictures from another year, half of them empty, the others with 16,381 birds.

| | GFLOPs per picture | Birds found | Answers that are right | False alarms per picture | Kind of bird right |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **Peri2Fovea-S** | **702** | **98.8%** | **96.2%** | **2.2** | 93.7% |
| The same network on regular tiles | 1,673 | 98.8% | 95.5% | 2.5 | 93.5% |
| [The detector made for this count](https://github.com/agentmorris/usgs-geese) | 33,280 | 97.7% | 93.1% | 4.0 | **98.2%** |

With a 47th of the computation it finds more birds than the detector made for this count (by 1.1 points, 95% interval: 0.3 to 2.0) and gives about half as many false alarms, although that one has also learned from pictures of the test year. That one is still better at telling the kinds of geese and ducks apart.

**Beside the networks published for this survey.** [May et al. 2025](https://doi.org/10.1016/j.ecoinf.2025.103387) have published four detectors and the names of their test pictures. On the 203 of these that are from the test year, with 16,775 birds, ours counts more exactly than all four, two of which need 54 times its computation:

| | Parameters | GFLOPs per picture | Birds found | Answers that are right | Count off by, per picture |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **Peri2Fovea&#8209;S** | 13.1M | **716** | 98.9% | **97.3%** | **2.2** |
| POLO-x | 68.1M | 38,598 | 98.8% | 92.9% | 5.6 |
| POLO-n | 3.0M | 1,203 | 99.0% | 91.5% | 7.0 |
| YOLOv8n | 3.0M | 1,213 | 96.9% | 91.5% | 7.1 |
| YOLOv8x | 68.1M | 38,610 | 98.5% | 90.3% | 7.7 |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/geese_dark.png">
  <img alt="Accuracy against computation on 203 goose pictures. Peri2Fovea-S reaches an F1 of 98 with 716 GFLOPs per picture, the same network on regular tiles 98 with 1,673. The published networks reach 94 to 96: POLO-n and YOLOv8n with about 1,200 GFLOPs, POLO-x and YOLOv8x with about 38,600." src="assets/geese_light.png">
</picture>

<sub>F1 joins the birds found and the answers that are right in one number. The lines show 95% intervals.</sub>

These four have also learned from other pictures of the test year, ours has not. They have never learned from empty pictures, so only pictures with birds are compared here.

A few pictures go a long way: after learning from only 401 of them, in about two hours on a laptop, S found 92.8% of the birds, and 95.0% of its answers were right.

## Birds on open water

Survey pictures of 80 megapixels, shrunk to 2 cm per pixel. After its small training on 401 goose pictures, S went on to learn from 38 of them, taken off Nantucket (Massachusetts), in 23 minutes on a laptop. The test: 9 pictures from another place and another year, over Lake Michigan, with 236 birds.

![Left, a picture of open water from a plane with twelve white frames and eighteen small orange ones. Right, six of the birds enlarged: a large gull in flight and five smaller birds on the water.](assets/open_water.jpg)

<sub>Left: one of the nine test pictures, with the 12 close looks that it chose (white) and its 18 finds (orange). All 18 are birds, one of the 19 there is missed. Right: six of the finds, enlarged.</sub>

| | GFLOPs per picture | Birds found | Answers that are right | False alarms per picture |
| :--- | ---: | ---: | ---: | ---: |
| **Peri2Fovea-S,** at 2 cm per pixel | **276** | 96.6% | 94.2% | 1.6 |
| [The detector published with the data](https://doi.org/10.1371/journal.pone.0288121), a Mask R-CNN, at full size | 56,420 | 91.5% | 96.9% | 0.8 |

With about a 200th of the computation it finds more birds, but gives more false alarms, mostly glints and foam. Taken together, the two are level within chance. The same holds for 20 other pictures from the flights off Nantucket, with 3,585 birds: 97.3% found and 94.3% right with 1,541 GFLOPs, against 96.8% and 96.8%.

## Street scenes: SODA-D

> [!NOTE]
> Measured with an earlier version. These numbers will be updated after a fresh run.

Small objects in images of 8 megapixels, all 7,428 test images, official metric:

| | GFLOPs per image | AP | AP50 |
| :--- | ---: | ---: | ---: |
| **Peri2Fovea-L** | **890** | **41.7** | **72.8** |
| [Dome-DETR-L with ReDHF](https://arxiv.org/abs/2611.07994), the best published result that we know of | 9,500 | 38.7 | 68.4 |

Ours starts from Objects365 weights, the other one from ImageNet weights, which is a head start for ours. The same plain network with the same start, on enlarged tiles as the benchmark's authors recommend, comes to the same accuracy with eight times the computation.

## With another network inside

The part that decides where to look closer only needs boxes and scores from the network inside. So another network can take its place, without any training of that network. We tried it with two public YOLO detectors, exactly as others had trained them (earlier version of our part; the computation per image follows from the pixels read):

| Network | Tested on | One look, at its best size | Tiles, [SAHI](https://github.com/obss/sahi) library | **Our close looks** |
| :--- | :--- | ---: | ---: | ---: |
| [YOLO11m](https://huggingface.co/EdgeFirst/visdrone-yolo11-det), trained on VisDrone | VisDrone, test-dev | 30.6 AP<br>260&nbsp;GFLOPs | 27.5 AP<br>460&nbsp;GFLOPs | **31.3 AP**<br>370&nbsp;GFLOPs |
| YOLO26m, trained on COCO | SODA-D, 300 validation images, the 5 classes that it knows | 19.2 AP<br>1,010&nbsp;GFLOPs | 22.0 AP<br>2,450&nbsp;GFLOPs | **28.5 AP**<br>**380&nbsp;GFLOPs** |

- The best tiling that we found on VisDrone reaches 31.3 AP as well, with 1,000 GFLOPs. On SODA-D, only our own part, with 2.1M parameters, had learned from the data.
- **The condition:** the network must know objects at the size at which the close looks show them. That size is set once for each network, without training. A YOLO26m that had learned SeaDronesSee only from whole, shrunken images became worse with close looks.
- **Trained together, they bring the most:** on SeaDronesSee, close looks lift our own networks by 6.5 (L) to 12.6 AP (N).

## How this was measured

- **One network, one pass:** no ensemble, no test-time augmentation, no flight data. Every row is one training run; between two of them, differences below about 1 AP are within chance.
- **Accuracy on SeaDronesSee:** COCO metric (AP over IoU 0.50 to 0.95) on the authors' 1,547 validation images, 8.4 megapixels on average, after training on the official training images only. An earlier version had 60.4 AP there and 60.4 AP on the hidden test images of the leaderboard. Tiles, single looks and all differences come from our own implementation of the metric, which is within 0.1 AP of the official tool.
- **Speed:** TensorRT in half precision, one image of 3840 × 2160 after the other, from the pixels in the computer's memory to the final boxes. Reading or decoding the file comes on top. The FPS of S were measured with an earlier training of the same network.
- **GFLOPs** count everything that our networks do for an image, averaged over the test images. For the YOLO networks they follow from the published figures and the pixels read, for the Mask R-CNN from a network of the same build, tile by tile.
- **Birds:** an answer is right if it lies within half a bird (18 pixels) of a labelled one that no better answer has taken. The score from which an answer counts was chosen on 60 other pictures. On open water it is right if its middle lies in a labelled box, the score was chosen on the 20 pictures off Nantucket for both detectors, and second answers for the same bird were removed by the same rule for both.
- **The networks published for the geese** ran as their authors run them. On all 748 of their test pictures they reach the published counting errors to within 0.04 birds per picture. An answer of theirs counts from the published score of 0.25. With the best score for each network in hindsight, POLO-x is off by 4.7 birds per picture and ours by 2.1.
- **Start weights:** COCO for N, S and the birds, Objects365 for L, SODA-D and the airport picture. Started from COCO, L reaches 61.0 AP on SeaDronesSee. The network inside is a [D-FINE](https://github.com/Peterande/D-FINE).
- **What SeaDronesSee does not show:** its training, validation and test images come from the same films. On films that it had never seen, an earlier L reached 52.2 AP (85.1 AP50).

## Status and contact

This page holds results. The code and the weights are not public, a paper is in preparation.

Do you have large images with small things in them? 50 to 100 pictures are enough to see what Peri2Fovea does with them. [Open an issue](https://github.com/darkscyla/Peri2Fovea/issues) to get in touch.

<sub>Pictures: SeaDronesSee and Izembek Lagoon (CC0); open water: U.S. Geological Survey and U.S. Fish and Wildlife Service; airport: Geobasis NRW (dl-de/zero-2-0). Last updated on 26 December 2026.</sub>
