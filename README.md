<a id="readme-top"></a>
<p align="center"><img src="assets/banner.svg" width="100%" alt="Peri2Fovea: from peripheral to foveal vision"></p>

<p align="center">
  An optimized architecture for object detection, tailored for high performance:
  it finds tiny objects in very large images, fast enough for live 4K video.
</p>

<p align="center">
  <a href="#the-idea"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/to_idea_dark.svg"><img src="assets/to_idea_light.svg" alt="The idea"></picture></a>
  <a href="#at-sea"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/to_sea_dark.svg"><img src="assets/to_sea_light.svg" alt="At sea"></picture></a>
  <a href="#birds-from-a-plane"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/to_birds_dark.svg"><img src="assets/to_birds_light.svg" alt="Birds"></picture></a>
  <a href="#streets"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/to_streets_dark.svg"><img src="assets/to_streets_light.svg" alt="Streets"></picture></a>
  <a href="#another-network-inside"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/to_network_dark.svg"><img src="assets/to_network_light.svg" alt="Other networks"></picture></a>
  <a href="#how-it-was-measured"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/to_method_dark.svg"><img src="assets/to_method_light.svg" alt="Method"></picture></a>
  <a href="#contact"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/to_contact_dark.svg"><img src="assets/to_contact_light.svg" alt="Contact"></picture></a>
</p>

![Three pictures side by side, each as a whole and with a part of it enlarged. The sea from a drone, with swimmers and boats. A sandbank from a plane, with gulls. An airport from above, with aircraft and full car parks. White frames mark where Peri2Fovea looked closer, orange frames what it found.](assets/worlds.webp)

<sub>Top: the whole picture. White frames: where Peri2Fovea chose to look closer. Bottom: a part of it, enlarged. Orange: what it found. It had not seen any of these pictures before.</sub>

<table>
  <tr>
    <td align="center" width="25%"><b>124 per second</b><br>4K images on an RTX 5090, with the largest version</td>
    <td align="center" width="25%"><b>37 per second</b><br>4K images on a laptop's RTX 2060, with the smallest version</td>
    <td align="center" width="25%"><b>1/8 of the computation</b><br>of cutting every image into tiles, at sea and in streets, with at least the same accuracy</td>
    <td align="center" width="25%"><b>1/187 of the computation</b><br>of the best network published for the goose count, with the smallest version, and closer to the true number</td>
  </tr>
</table>

## The idea

A swimmer in a 4K picture from a drone is about 40 pixels long, a goose from a survey plane 35, a car in an aerial photograph 15. Shrunk to the 640 pixels that many detectors read, 7, 3 and 2 of them are left. Reading every pixel at full size instead takes many times the computation.

Peri2Fovea does what the eye does: one look at the whole image, then close looks only where they help. The architecture is the same for every kind of picture, only the training differs.

![Two halves side by side. Left, Peri2Fovea with its own close looks finishes 358 pictures in ten seconds, with 58.1 AP and 40 GFLOPs a picture. Right, the same network on regular tiles finishes 100, with 57.4 AP and 317 GFLOPs a picture.](assets/race.webp)

<sub>Ten seconds on a laptop, in real time: the same network, left with the close looks that it chooses, right on regular tiles. An eighth of the computation, and an accuracy that is 0.6 AP higher (95% interval: 0.3 to 1.2).</sub>

## Results at a glance

<p align="center">
  <a href="#at-sea"><img src="assets/card_sea.svg" width="266" alt="At sea: 61.2 AP on SeaDronesSee with 452 GFLOPs per image"></a>
  <a href="#birds-from-a-plane"><img src="assets/card_birds.svg" width="266" alt="Birds from a plane: 99.0% found at Izembek Lagoon with 707 GFLOPs per picture"></a>
  <a href="#on-open-water"><img src="assets/card_water.svg" width="266" alt="On open water: 97.9% of the birds found with 282 GFLOPs per picture"></a>
  <a href="#streets"><img src="assets/card_streets.svg" width="266" alt="Streets: 41.7 AP on SODA-D with 890 GFLOPs per image"></a>
  <a href="#another-network-inside"><img src="assets/card_network.svg" width="266" alt="Another network inside: 6.5 AP more for a YOLO26m than on tiles, with a sixth of the computation"></a>
  <a href="#how-it-was-measured"><img src="assets/card_method.svg" width="266" alt="How it was measured: one network, one pass"></a>
</p>

In progress, with numbers after a fresh run: cities, harbours and airports from above ([DOTA](https://captain-whu.github.io/DOTA/)) and city streets from drones ([VisDrone](https://github.com/VisDrone/VisDrone-Dataset)).

## At sea

[SeaDronesSee](https://github.com/Ben93kie/SeaDronesSee) is a public benchmark for search and rescue: swimmers, boats, buoys and life-saving equipment, seen from drones. It is the one on which everything has been measured so far: accuracy, computation and speed.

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

- **First on the public [leaderboard](https://macvi.org/leaderboard/airborne/seadronessee/object-detection-v2),** with 66.1 AP on hidden test images (27 December 2026, 999 entries). These are the detections of L, moved by the [drift in the benchmark's labels](#label-drift). L itself has 61.0 AP there, and three other teams are ahead of it. None of the 39 entries of others with 57 AP or more states more than 15 images per second, L does 124 (as given by their authors; most leave a placeholder there).
- **Against regular tiles,** the usual way to find small objects: the same networks need eight times the computation and come out slightly less accurate, by 0.6 AP for N (95% interval: 0.3 to 1.2), 0.5 for S (-0.2 to 0.9) and 0.4 for L (-0.1 to 0.7).
- **Against a single look at the whole image:** the same networks reach 45.5 AP with 17 GFLOPs (N), 51.5 with 62 (S) and 54.7 with 205 (L).
- **Against published results on the same images:** [YOLO26m](https://huggingface.co/dronefreak/seadronessee-yolo26m) has 49.6 AP with 75 GFLOPs. The [winner of the 2022 challenge](https://arxiv.org/abs/2211.13508) has 61.7 AP with about 8,000 GFLOPs (our estimate), 18 times as many as L.
- **At another sea, with another drone:** in 198 pictures from Tuscany ([MOBDrone](https://doi.org/10.5281/zenodo.5996890)) that it had never seen, L finds 94% of the people outside of boats and all 75 boats, but takes some stones on the sea bed for swimmers. With 50 labelled pictures from there and 21 minutes of training on a laptop, S goes from 1.97 false alarms per picture to 0.17 and still finds 98% of the people.

<a id="label-drift"></a>
<details>
<summary><b>A finding about this benchmark: its labels run ahead</b></summary>
<br>

![Four close-ups from the validation images: a swimmer, a jet ski, a buoy and another swimmer. The orange frame, the benchmark's own label, lies beside each of them.](assets/labels.webp)

<sub>The benchmark's own labels on its own validation images, some of the largest shifts. Most are only a few pixels.</sub>

When the drone moves, the labels of SeaDronesSee lie about one video frame ahead of the objects. Its authors [described a drag in the labels](https://arxiv.org/abs/2211.13508) in 2022. That it is one frame along the motion is our finding.

Shifting our boxes by as much lifts Peri2Fovea-L from 61.2 to 65.6 AP on the validation images, without finding a single object more, and makes the boxes less accurate. So we list it under a name of its own, *LabelDrift*, and not as a better detector. With 66.1 AP it is first on the leaderboard (27 December 2026). The entry in second place, TGAR, uses the finding too and credits it.

</details>

## Birds from a plane

### Geese at Izembek Lagoon

Pictures of 50 megapixels from the [count of geese, ducks and gulls](https://lila.science/datasets/izembek-lagoon-waterfowl) at a lagoon in Alaska. Peri2Fovea learned from 5,902 of them, 3,288 with birds. The test: 300 pictures from another year, half of them empty, the others with 16,381 birds.

| | GFLOPs per picture | Time per picture, laptop | Birds found | Answers that are right | False alarms per picture | Kind of bird right |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Peri2Fovea-N** | **176** | **0.12 s** | 98.8% | 95.6% | 2.5 | 93.7% |
| **Peri2Fovea-S** | 707 | 0.22 s | **99.0%** | **95.9%** | **2.3** | 94.9% |
| S on regular tiles | 1,673 | 0.52 s | **99.0%** | 95.0% | 2.8 | 94.8% |
| [The detector made for this count](https://github.com/agentmorris/usgs-geese) | 33,280 | 1.9 s | 97.7% | 93.1% | 4.0 | **98.2%** |

**S** finds more birds than the detector made for this count (by 1.4 points, 95% interval: 0.6 to 2.2) and gives fewer false alarms, with a 47th of the computation and in an eighth of the time. **N** finds more than that detector, too (by 1.1 points, 0.3 to 2.0), with a 189th of the computation. That detector has also learned from other pictures of the test year, ours have not. It is still better at telling the kinds of geese and ducks apart.

**Known weakness:** tight flocks of small birds (12 of the survey's 9,267 pictures). There S finds 69% of the birds with 761 GFLOPs per picture, N 37% with 188, the detector made for this count 80% with 33,280. S and N learned from eight of these pictures, that detector from ten. In similarly tight flocks of geese and gulls, S finds 98%, that detector 97%.

**Beside the networks published for this survey.** [May et al. 2025](https://doi.org/10.1016/j.ecoinf.2025.103387) have published four detectors and the names of their test pictures. On 202 of the 203 that are from the test year ([why not all](#how-it-was-measured)), with 16,774 birds, N and S both count more exactly than all four. N also needs the least computation, a sixth of that of POLO-n and a 187th of that of POLO-x:

| | Parameters | GFLOPs per picture | Time per picture, laptop | Birds found | Answers that are right | Count off by, per picture |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Peri2Fovea&#8209;N** | 6.4M | **206** | **0.14 s** | 99.0% | 96.9% | 2.2 |
| **Peri2Fovea&#8209;S** | 13.1M | 719 | 0.23 s | **99.2%** | **97.4%** | **1.9** |
| POLO-x | 68.1M | 38,598 | 2.1 s | 98.8% | 94.2% | 4.5 |
| POLO-n | 3.0M | 1,203 | 0.17 s | 99.0% | 92.7% | 5.8 |
| YOLOv8n | 3.0M | 1,213 | 0.18 s | 96.9% | 92.6% | 6.1 |
| YOLOv8x | 68.1M | 38,610 | 2.1 s | 98.4% | 91.4% | 6.6 |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/geese_dark.png">
  <img alt="Accuracy against computation on 202 goose pictures. Peri2Fovea reaches an F1 of 98.0 with 206 GFLOPs per picture (N) and of 98.3 with 719 (S), the same networks on regular tiles 97.7 with 466 and 98.0 with 1,673. The published networks reach 95 to 96: POLO-n and YOLOv8n with about 1,200 GFLOPs, POLO-x and YOLOv8x with about 38,600." src="assets/geese_light.png">
</picture>

<sub>F1 joins the birds found and the answers that are right in one number. The lines show 95% intervals.</sub>

On this graphics card the time does not follow the GFLOPs: S computes less than the two small published networks and still takes longer, because it looks in many small steps, and each of them costs time.

These four have also learned from other pictures of the test year, ours have not. They have never learned from empty pictures, so only pictures with birds are compared here.

A few pictures go a long way: after learning from only 401 of them, in about two hours on a laptop, S found 92.8% of the birds, and 95.0% of its answers were right.

### On open water

Can a detector that has learned from geese at a lagoon find other birds on the open sea? The U.S. Geological Survey has published [labelled pictures](https://doi.org/10.5066/P9CBZQV1) from survey planes, 80 megapixels each, with sea ducks, gulls and others. The goose detector went on learning with 38 of them, taken off Nantucket (Massachusetts), for 20 minutes on a laptop. The test is another place and another year: 9 pictures of Lake Michigan with 236 birds.

| | GFLOPs per picture | Birds found | Answers that are right | False alarms per picture |
| :--- | ---: | ---: | ---: | ---: |
| **Peri2Fovea-S** | 282 | **97.9%** | 96.2% | 1.0 |
| The same before the 38 pictures | **206** | 93.2% | **96.9%** | **0.8** |
| [The detector published with the data](https://doi.org/10.1371/journal.pone.0288121) | 56,420 | 91.5% | **96.9%** | **0.8** |

It is more accurate than the published one here: F1 97.1 against 94.1 (95% interval of the difference: 1.2 to 5.1), for a 200th of the computation. A good part of that comes from the size it needs: ours reads the pictures shrunk to 2 cm per pixel, a size common in surveys for wind farms, the published one reads them at full size.

![Left, a picture of open water from a plane. Birds are only in its right third, and there lie six white frames and 22 small orange ones. Right, six of the birds enlarged: ducks on the water, brown ones and black and white ones.](assets/open_water.webp)

<sub>Left: one of the nine test pictures, with the 6 close looks that it chose (white) and its 22 finds (orange): all birds that are there, and nothing wrong. In all nine together it misses 5 birds and gives 9 false alarms, mostly patches of spray. Right: six of the finds, enlarged.</sub>

The test is small. On 20 other pictures from the flights off Nantucket, with 3,585 birds, the two are level: F1 97.0 against 96.8 (difference: -0.8 to 1.5), with 1,697 instead of 56,420 GFLOPs.

## Streets

> [!NOTE]
> Measured with an earlier version. These numbers will be updated after a fresh run.

[SODA-D](https://shaunyuan22.github.io/SODA/): small vehicles, people, traffic signs and lights in images of 8 megapixels. All 7,428 test images, official metric:

| | GFLOPs per image | AP | AP50 |
| :--- | ---: | ---: | ---: |
| **Peri2Fovea-L** | **890** | **41.7** | **72.8** |
| [Dome-DETR-L with ReDHF](https://arxiv.org/abs/2611.07994), the best published result that we know of | 9,500 | 38.7 | 68.4 |

Ours starts from Objects365 weights, the other one from ImageNet weights, which is a head start for ours. The same plain network with the same start, on enlarged tiles as the benchmark's authors recommend, comes to the same accuracy with eight times the computation.

## Another network inside

The part that decides where to look closer only needs boxes and scores from the network inside. So another network can take its place, without any training of that network. We tried it with two public YOLO detectors, exactly as others had trained them (earlier version of our part; the computation per image follows from the pixels read):

| Network | Tested on | One look, at its best size | Tiles, [SAHI](https://github.com/obss/sahi) library | **Our close looks** |
| :--- | :--- | ---: | ---: | ---: |
| [YOLO11m](https://huggingface.co/EdgeFirst/visdrone-yolo11-det), trained on VisDrone | VisDrone, test-dev | 30.6 AP<br>260&nbsp;GFLOPs | 27.5 AP<br>460&nbsp;GFLOPs | **31.3 AP**<br>370&nbsp;GFLOPs |
| YOLO26m, trained on COCO | SODA-D, 300 validation images, the 5 classes that it knows | 19.2 AP<br>1,010&nbsp;GFLOPs | 22.0 AP<br>2,450&nbsp;GFLOPs | **28.5 AP**<br>**380&nbsp;GFLOPs** |

- The best tiling that we found on VisDrone reaches 31.3 AP as well, with 1,000 GFLOPs. On SODA-D, only our own part, with 2.1M parameters, had learned from the data.
- **The condition:** the network must know objects at the size at which the close looks show them. That size is set once for each network, without training. A YOLO26m that had learned SeaDronesSee only from whole, shrunken images became worse with close looks.
- **Trained together, they bring the most:** on SeaDronesSee, close looks lift our own networks by 6.5 (L) to 12.6 AP (N).

## How it was measured

**One network, one pass:** no ensemble, no test-time augmentation, no flight data. Every row is one training run; between two of them, differences below about 1 AP are within chance.

<details>
<summary><b>Accuracy on SeaDronesSee</b></summary>
<br>

COCO metric (AP over IoU 0.50 to 0.95) on the authors' 1,547 validation images, 8.4 megapixels on average, after training on the official training images only. L has 61.2 AP on them and 61.0 AP on the hidden test images of the leaderboard. Tiles, single looks and all differences come from our own implementation of the metric, which is within 0.1 AP of the official tool.

</details>

<details>
<summary><b>Speed and computation</b></summary>
<br>

**Speed:** TensorRT in half precision, one image of 3840 × 2160 after the other, from the pixels in the computer's memory to the final boxes. Reading or decoding the file comes on top.

**Time per goose picture:** on a laptop with an RTX 2060, with the same software for all networks, so those of others run faster here than as their authors run them. Mean of ten pictures without and ten with birds, in the second table of the ten with birds. All draw about 80 watts there, so energy follows time: 9 joules per picture for N, 17 for S, 42 for S on regular tiles, 150 for the detector made for the count, 171 for POLO-x.

**GFLOPs** count everything that our networks do for an image, averaged over the test images. For the YOLO networks they follow from the published figures and the pixels read, for the Mask R-CNN from a network of the same build, tile by tile.

</details>

<details>
<summary><b>Birds, and the networks published for them</b></summary>
<br>

**Birds:** an answer is right if it lies within half a bird (18 pixels) of a labelled one that no better answer has taken. The settings and the score from which an answer counts were chosen on 60 other pictures. On open water it is right if its middle lies in a labelled box, the score was chosen on the 20 pictures off Nantucket for both detectors, and second answers for the same bird were removed by the same rule for both.

**The networks published for the geese** ran as their authors run them. On all 748 of their test pictures they reach the published counting errors to within 0.04 birds per picture. An answer of theirs counts from the published score of 0.25. With the best score for each network in hindsight, POLO-x is off by 3.7 birds per picture, N by 1.8 and S by 1.6. One picture of the 203 from the test year counts for nobody (CAM31006 of 9 October 2019): it shows a flock of small birds in flight that has no labels, so every bird found there would be a false alarm, for N and S as for the four. With it POLO-x is off by 5.6, N by 2.9 and S by 3.2.

</details>

<details>
<summary><b>Start weights</b></summary>
<br>

COCO for N, S and the birds, Objects365 for L, SODA-D and the airport picture. Started from COCO, L reaches 61.0 AP on SeaDronesSee. The network inside is a [D-FINE](https://github.com/Peterande/D-FINE).

</details>

**What SeaDronesSee does not show:** its training, validation and test images come from the same films. On films that it had never seen, an earlier L reached 52.2 AP (85.1 AP50).

## Contact

This page holds results. The code and the weights are not public, a paper is in preparation.

Do you have large images with small things in them? 50 to 100 pictures are enough to see what Peri2Fovea does with them.

<p align="center"><a href="https://github.com/darkscyla/Peri2Fovea/issues"><img src="assets/ask.svg" alt="Open an issue"></a></p>

<br>

<p align="center"><sub>Pictures: SeaDronesSee and Izembek Lagoon (CC0); open water: U.S. Geological Survey and U.S. Fish and Wildlife Service; airport: Geobasis NRW (dl-de/zero-2-0). Last updated on 27 December 2026.<br><a href="#readme-top">Back to the top</a></sub></p>
