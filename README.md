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

![Two halves side by side. Left, Peri2Fovea with its own close looks finishes 358 pictures in ten seconds, with 58.1 AP. Right, the same network on regular tiles finishes 100, with 57.4 AP.](assets/race.webp)

<sub>Ten seconds on a laptop, in real time: the same network, left with the close looks that it chooses, right on regular tiles. Its accuracy is 0.6 AP higher (95% interval: 0.3 to 1.2).</sub>

## What it has been tested on

| Pictures | What it finds | Data | State |
| :--- | :--- | :--- | :--- |
| **The sea,** from drones | swimmers, boats, buoys, life-saving equipment | [SeaDronesSee](https://github.com/Ben93kie/SeaDronesSee) | **61.2 AP,** [measured in full](#at-sea-seadronessee) |
| **Birds,** from a plane | geese, ducks and gulls | [Izembek Lagoon](https://lila.science/datasets/izembek-lagoon-waterfowl) | **92.8% found, 95.0% right,** [first training](#birds-from-a-plane-izembek-lagoon), the full one comes next |
| **Streets** | vehicles, people, traffic signs and lights | [SODA-D](https://shaunyuan22.github.io/SODA/) | **41.7 AP,** [earlier version](#street-scenes-soda-d) |
| **Cities, harbours, airports,** from above | vehicles, ships, aircraft, storage tanks | [DOTA](https://captain-whu.github.io/DOTA/) | in work, numbers after a fresh run |
| **City streets,** from drones | vehicles and people | [VisDrone](https://github.com/VisDrone/VisDrone-Dataset) | in work, numbers after a fresh run |
| **Birds on open water,** from a plane | sea ducks, gulls and others | [USGS](https://doi.org/10.5066/P9CBZQV1) | in work |

## At sea: SeaDronesSee

A public benchmark for search and rescue, and the one on which everything has been measured so far: accuracy, computation and speed.

| Peri2Fovea | Parameters | GFLOPs per image | AP | AP50 | AP75 | FPS at 4K, RTX 5090 | FPS at 4K, laptop with RTX 2060 |
| :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **N** | 4.2M | 40 | 58.1 | 89.6 | 61.9 | **235** | **37** |
| **S** | 11.0M | 144 | 60.7 | 91.5 | 65.9 | **187** | **24** |
| **L** | 32.0M | 452 | 61.2 | 91.4 | 66.6 | **124** | **15** |

There is no M, because the accuracy has already levelled off: from S to L it rises by only 0.5 AP, and an X with 63.4M parameters does not get past 61.0 AP. So we saved the resources for training an M.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/chart_dark.png">
  <img alt="Accuracy against computation on SeaDronesSee. Peri2Fovea reaches 58 to 61 AP with 40 to 452 GFLOPs per image. The same networks on regular tiles need eight times as much for slightly less accuracy, and with one look at the whole image they reach 45 to 55 AP." src="assets/chart_light.png">
</picture>

- **Against regular tiles,** the usual way to find small objects: the same networks need eight times the computation and come out slightly less accurate, by 0.6 AP for N (95% interval: 0.3 to 1.2) and 0.4 AP for L (-0.1 to 0.7).
- **Against a single look at the whole image:** the same networks reach 45.5 (N) to 54.7 AP (L).
- **Against published results on the same images:** [YOLO26m](https://huggingface.co/dronefreak/seadronessee-yolo26m) has 49.6 AP, the [winner of the 2022 challenge](https://arxiv.org/abs/2211.13508) 61.7 AP.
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

Pictures of 50 megapixels from the count of geese at a lagoon in Alaska. S learned from only 401 of them, in about two hours on a laptop. The test: 300 pictures from another year, half of them empty, the others with 16,381 birds.

| | Learned from | GFLOPs per picture | Birds found | Answers that are right |
| :--- | ---: | ---: | ---: | ---: |
| **Peri2Fovea-S** | **401 pictures** | **903** | 92.8% | 95.0% |
| The same network on regular tiles | 401 pictures | 1,673 | 95.0% | 94.4% |
| [The detector made for this count](https://github.com/agentmorris/usgs-geese) | 4,239 pictures | 33,280 | 97.7% | 93.1% |

With a tenth of the pictures to learn from and a 37th of the computation, it still misses more birds than the detector made for this count, and it cannot tell the kinds of geese apart yet. The training on all 5,902 pictures comes next.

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

The part that decides where to look closer only needs boxes and scores from the network inside. So another network can take its place, without any training of that network. We tried it with two public YOLO detectors, exactly as others had trained them (AP, earlier version of our part):

| Network | Tested on | One look, at its best size | Tiles, [SAHI](https://github.com/obss/sahi) library | **Our close looks** |
| :--- | :--- | ---: | ---: | ---: |
| [YOLO11m](https://huggingface.co/EdgeFirst/visdrone-yolo11-det), trained on VisDrone | VisDrone, test-dev | 30.6 | 27.5 | **31.3** |
| YOLO26m, trained on COCO | SODA-D, 300 validation images, the 5 classes that it knows | 19.2 | 22.0 | **28.5** |

- The best tiling that we found on VisDrone reaches 31.3 AP as well, with 2.8 times the pixels. On SODA-D, only our own part, with 2.1M parameters, had learned from the data.
- **The condition:** the network must know objects at the size at which the close looks show them. That size is set once for each network, without training. A YOLO26m that had learned SeaDronesSee only from whole, shrunken images became worse with close looks.
- **Trained together, they bring the most:** on SeaDronesSee, close looks lift our own networks by 6.5 (L) to 12.6 AP (N).

## How this was measured

- **One network, one pass:** no ensemble, no test-time augmentation, no flight data. Every row is one training run; between two of them, differences below about 1 AP are within chance.
- **Accuracy on SeaDronesSee:** COCO metric (AP over IoU 0.50 to 0.95) on the authors' 1,547 validation images, 8.4 megapixels on average, after training on the official training images only. An earlier version had 60.4 AP there and 60.4 AP on the hidden test images of the leaderboard. Tiles, single looks and all differences come from our own implementation of the metric, which is within 0.1 AP of the official tool. In the chart, the points of S on tiles and with one look come from an earlier training of S.
- **Speed:** TensorRT in half precision, one image of 3840 × 2160 after the other, from the pixels in the computer's memory to the final boxes. Reading or decoding the file comes on top.
- **GFLOPs** include the look at the whole image and all close looks.
- **Birds:** an answer is right if it lies within half a bird (18 pixels) of a labelled one that no better answer has taken. The score from which an answer counts was chosen on 60 other pictures.
- **Start weights:** COCO for N, S and the birds, Objects365 for L, SODA-D and the airport picture. Started from COCO, L reaches 61.0 AP on SeaDronesSee. The network inside is a [D-FINE](https://github.com/Peterande/D-FINE).
- **What SeaDronesSee does not show:** its training, validation and test images come from the same films. On films that it had never seen, an earlier L reached 52.2 AP (85.1 AP50).

## Status and contact

This page holds results. The code and the weights are not public, a paper is in preparation.

Do you have large images with small things in them? 50 to 100 pictures are enough to see what Peri2Fovea does with them. [Open an issue](https://github.com/darkscyla/Peri2Fovea/issues) to get in touch.

<sub>Pictures: SeaDronesSee and Izembek Lagoon (CC0); airport: Geobasis NRW (dl-de/zero-2-0). Last updated on 26 December 2026.</sub>
