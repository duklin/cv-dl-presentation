---
theme: default
title: Computer Vision in Practice
colorSchema: light
duration: 45min
transition: none
fonts:
  sans: Helvetica Neue
  mono: Menlo
  provider: none
layout: default
---

<svg viewBox="0 0 880 440" class="w-full">
<rect x="20" y="56" width="770" height="180" fill="none" stroke="#167a4f" stroke-width="4"/>
<rect x="18" y="22" width="146" height="34" fill="#167a4f"/>
<text x="30" y="46" font-weight="700" style="font-size:20px;fill:#fff">ground truth</text>
<rect x="48" y="86" width="790" height="180" fill="none" stroke="#c8421b" stroke-width="4"/>
<rect x="698" y="266" width="142" height="34" fill="#c8421b"/>
<text x="710" y="290" font-weight="700" style="font-size:20px;fill:#fff">lecture 0.98</text>
<text style="font-size:53px" x="72" y="180" font-weight="700">Computer Vision in Practice</text>
<text v-click style="font-size:30px" x="20" y="352" font-weight="700">The name-dropping edition</text>
<text style="font-size:21px" x="20" y="314">A tour of the tools, from images to a working detector</text>
<text style="font-size:21px" x="20" y="402" font-weight="700">Dushko Klincharov</text>
<text x="20" y="429" style="font-size:18px;fill:#566072">Guest lecture, Machine Vision</text>
<g style="font-size:18px"><a href="mailto:dushko.klincharov@codechem.com"><text x="340" y="402" style="fill:#167a4f">dushko.klincharov@codechem.com</text></a>
<a href="https://www.linkedin.com/in/dushko-klincharov/" target="_blank"><text x="340" y="429" style="fill:#167a4f">linkedin.com/in/dushko-klincharov</text></a></g>
</svg>

<!--
**Time: 0.5 min (0:00 to 0:30)**

- Welcome, thank the professor and the students.
- The orange box is what we will build today: a box, a class name and a confidence. The green one is the correct answer, drawn by a human.
- They do not match perfectly. Later we will measure by how much. Green means truth and orange means prediction in the metrics part too.
- Tell them to interrupt with questions at any time.
- [click] "Name-dropping edition": you will hear many tool names today. Nobody has to remember them all. The goal is to know what exists and when to use it.
-->

---

# My path through computer vision

<div class="three mt-8 text-[21px]">
<div>

## Bachelor's thesis
Real-time object detection with YOLOv3, in C++ and CUDA<br><a href="https://theses.finki-hub.com/?thesis=bzvpyz" target="_blank" class="ref">Thesis at FINKI</a>

</div>
<div>

## Agriculture
Finding pollen beetles on oilseed rape with a two-stage detector<br><a href="https://ag.xarvio.com/global" target="_blank" class="ref">xarvio</a>

</div>
<div>

## Agriculture
Crop yield estimation from drone images of 100+ sugar cane fields<br><a href="https://ag.xarvio.com/global" target="_blank" class="ref">xarvio</a>

</div>
<div>

## Master's thesis
Neural reflectance fields: rendering real materials learned from photos<br><a href="https://www.informatik.uni-bonn.de/en/studies/master-programs/master-computer-science/msc-cs" target="_blank" class="ref">University of Bonn</a>

</div>
<div>

## Digital publishing
Detecting page layout so screen readers can read documents aloud<br><a href="https://inclusivedocs.com/" target="_blank" class="ref">InclusiveDocs</a>

</div>
<div>

## Solar energy
Segmenting roofs, trees and pools in satellite images to find space for panels<br><a href="https://enervio.io/" target="_blank" class="ref">Enervio</a>

</div>
</div>

<!--
**Time: 2.5 min (0:30 to 3:00)**

- I graduated here at FCSE, so I sat where you are sitting now. Then I did my master's at the University of Bonn, in Germany, with a focus on computer graphics.
- My bachelor's thesis was YOLOv3. Today we use YOLO26. Same idea, many years of improvements.
- Beetles: tiny objects, many per image. Remember this when we talk about small objects and mAP.
- Yield estimation: I built everything from the annotation tool to the training pipeline and hyperparameter tuning. It is the same pipeline you will see today.
- Master's thesis is the graphics side: instead of asking "what is in the image", ask "how does this material reflect light".
- Solar: YOLO segmentation behind a FastAPI service. Exactly the setup in the inference part.

**Ask the audience:** Who has already trained a neural network? Who has done it on images?
Use the show of hands to decide how fast to go through the training part.
-->

---

# Today: from raw images to a running service

<svg viewBox="0 0 880 340" class="w-full mt-6">
<defs><marker id="a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#14213d"/></marker></defs>
<g fill="#eef2f7" stroke="#14213d" stroke-width="2">
<rect x="4" y="60" width="140" height="70"/><rect x="187" y="60" width="140" height="70"/><rect x="370" y="60" width="140" height="70"/><rect x="553" y="60" width="140" height="70"/><rect x="736" y="60" width="140" height="70"/>
</g>
<g style="font-size:23px" font-weight="700" text-anchor="middle">
<text x="74" y="103">Label</text><text x="257" y="103">Train</text><text x="440" y="103">Evaluate</text><text x="623" y="103">Tune</text><text x="806" y="103">Deploy</text>
</g>
<g stroke="#14213d" stroke-width="2.5" marker-end="url(#a)">
<path d="M146 95H184"/><path d="M329 95H367"/><path d="M512 95H550"/><path d="M695 95H733"/>
</g>
<g text-anchor="middle" style="font-size:17px;fill:#566072">
<text x="74" y="162">Roboflow</text><text x="74" y="186">Label Studio</text><text x="74" y="210">SAM</text>
<text x="257" y="162">Ultralytics YOLO</text>
<text x="440" y="162">IoU, precision,</text><text x="440" y="186">recall, mAP</text>
<text x="623" y="162">TensorBoard</text><text x="623" y="186">Ray Tune</text>
<text x="806" y="162">FastAPI</text><text x="806" y="186">ONNX Runtime</text>
</g>
<g v-click>
<path d="M806 215V275H74V226" fill="none" stroke="#c8421b" stroke-width="2.5" marker-end="url(#a)"/>
<text x="440" y="310" font-weight="700" text-anchor="middle" style="font-size:20px;fill:#c8421b">Images the model gets wrong go back to labeling</text>
</g>
</svg>

<!--
**Time: 1.5 min (3:00 to 4:30)**

- Five steps. Each part of the lecture covers one or two of them.
- The tools change every few years. The steps do not.
- [click] It is a loop, not a line. The first model is never the last one.
- The images the model fails on are the most valuable ones you can label next.
- If we want hands-on practice, that can be a second session.
-->

---

# Computer vision is much more than deep learning

<div class="modules">
<div class="row"><h2>Images in and out</h2><div><b>core</b><br>images as matrices</div><div><b>imgcodecs</b><br>image files</div><div><b>videoio</b><br>cameras and video files</div><div><b>highgui</b><br>simple windows</div></div>
<div class="row" v-click="1"><h2>Improve and combine</h2><div><b>imgproc</b><br>filters, warping, color, histograms</div><div><b>photo</b><br>denoising, inpainting</div><div><b>stitching</b><br>panoramas</div></div>
<div class="row" v-click="2"><h2>Find and follow</h2><div><b>features</b><br>keypoints, descriptors, matching</div><div><b>objdetect</b><br>faces and other known objects</div><div><b>video</b><br>motion, background, tracking</div></div>
<div class="row" v-click="3"><h2>Cameras and 3D</h2><div><b>calib</b><br>camera calibration</div><div><b>stereo</b><br>depth from two cameras</div><div><b>geometry</b><br>shape fitting, multi-view 3D</div><div><b>ptcloud</b><br>point clouds, meshes, 3D reconstruction</div></div>
<div class="row today" v-click="4"><h2>Deep learning</h2><div><b>dnn</b><br>deep neural networks</div><p>Today is mostly about this one module out of fifteen.</p></div>
</div>

<div class="source">Main modules of OpenCV 5.1, <a href="https://docs.opencv.org/5.1.0/d1/dfb/intro.html" target="_blank">docs.opencv.org/5.1.0</a>. The grouping is mine.</div>

<style>
.row { display: grid; grid-template-columns: 165px repeat(4, 1fr); gap: 16px; padding: 8px 0; border-top: 1px solid var(--line); font-size: 16px; line-height: 1.35; }
.row h2 { font-size: 18px !important; margin: 0 !important; }
.row p { grid-column: 3 / -1; margin: 0; align-self: center; font-size: 19px; }
.today h2, .today b { color: var(--pred); }
</style>

<!--
**Time: 1.5 min (4:30 to 6:00)**

- These are the main modules of OpenCV 5. Do not read them out, name one example per group.
- First group: every program starts here. An image is just a matrix.
- [click] Classic image processing: blur, sharpen, change colors, remove noise, build a panorama.
- [click] Find the same point in two images, detect motion, track an object. Most of it needs no training data.
- [click] Pure geometry from your course: how a 3D point lands on a 2D image, and how to go back.
- [click] Deep learning is one module out of fifteen.
- If a threshold and a contour solve the problem, use them. No labels, no GPU, and you can explain every step.

**Ask the audience:** You need to count white pills on a black conveyor belt. Do you train a neural network?
Expected answer: no. Threshold, then count connected components. Deep learning starts to pay off when lighting, background or shape vary a lot.
-->

---

# The model learns your labels, mistakes included

<svg viewBox="0 0 880 235" class="w-full">
<defs><g id="tree"><rect width="260" height="180" fill="#eef2f7"/><circle cx="85" cy="80" r="32" fill="#8d99a9"/><rect x="80" y="110" width="10" height="34" fill="#7b8798"/><circle cx="190" cy="92" r="25" fill="#8d99a9"/><rect x="186" y="115" width="8" height="29" fill="#7b8798"/></g></defs>
<g fill="none" stroke-width="4">
<g transform="translate(5 0)"><use href="#tree"/><rect x="51" y="46" width="68" height="100" stroke="#167a4f"/><rect x="163" y="65" width="54" height="81" stroke="#167a4f"/></g>
<g transform="translate(310 0)"><use href="#tree"/><rect x="20" y="15" width="125" height="150" stroke="#c8421b"/><rect x="155" y="30" width="92" height="138" stroke="#c8421b"/></g>
<g transform="translate(615 0)"><use href="#tree"/><rect x="51" y="46" width="68" height="100" stroke="#167a4f"/></g>
</g>
<g style="font-size:19px" font-weight="700"><text x="5" y="214">Tight and complete</text><text x="310" y="214">Too loose</text><text x="615" y="214">One tree is missing</text></g>
</svg>

<v-clicks>

- A missing box teaches the model that this object is **background**.
- Write the rules down first: do half-hidden objects count?
- Label some images yourself. It is the best way to **get to know your data**.

</v-clicks>

<!--
**Time: 1 min (6:00 to 7:00)**

- Before you change the model, look at your labels. This is where most problems are.
- [click] A missing label is worse than a missing image. The model is punished for being right.
- [click] Two people without written rules will label the same image differently.
- [click] Annotating is boring but important. After a few hundred images you know the hard cases, the rare classes, the bad lighting and the unclear rules. No metric tells you that. Do it even if a tool labels the rest for you.

**Ask the audience:** In the third picture, the model finds the second tree. What happens to the loss?
Expected answer: it goes up. The correct detection counts as a false positive.
-->

---

# Rules of thumb for annotating

<div class="rule-row"><h2>Start</h2><div><b>Start small</b><br>Label 50 to 100 images, train, look at the mistakes</div><div><b>Let two people label the same 50 images</b><br>If they disagree, fix the rules first</div></div>
<div class="rule-row" v-click="1"><h2>Draw</h2><div><b>Label every object, or leave the image out</b><br>Half-labeled images teach the wrong thing</div><div><b>Draw tight boxes</b><br>Around the visible part, the same way every time</div></div>
<div class="rule-row" v-click="2"><h2>Collect</h2><div><b>Variety beats quantity</b><br>500 images from 20 places, not 5,000 from one</div><div><b>Add some images with no objects</b><br>A few percent, to reduce false alarms</div></div>
<div class="rule-row" v-click="3"><h2>Classes</h2><div><b>Merge classes people can’t tell apart</b><br>If you can’t see the difference, the model can’t learn it</div><div><b>Aim for 500+ images per class</b><br>A starting point for detection, not a law</div></div>

<div class="source">500+ images per class: <a href="https://github.com/roboflow/computer-vision-skills/blob/main/skills/roboflow-universe/SKILL.md" target="_blank">Roboflow</a>. The share of empty images: <a href="https://github.com/ultralytics/skills/blob/main/plugins/yolo/skills/yolo-datasets/SKILL.md" target="_blank">Ultralytics</a>.</div>

<!--
**Time: 1 min (7:00 to 8:00)**

- These are starting points, not laws. Do not read them all, pick one per row.
- Start small: you find unclear rules after 50 images, not after 5,000.
- Two people: the model cannot be more consistent than its labels.
- [click] An unlabeled object counts as background, so finding it is punished.
- Tight boxes: decide once whether you draw the visible part or guess the hidden part, then stick to it.
- [click] New places, light and cameras teach more than another thousand similar images.
- An image without objects needs no boxes, but it must really be empty.
- [click] You can always split a class later, when you have better images.
-->

---

# Rules of thumb for splitting

<svg viewBox="0 0 880 62" class="w-full">
<rect x="0" y="4" width="612" height="42" fill="#14213d"/><rect x="617" y="4" width="172" height="42" fill="#8d99a9"/><rect x="794" y="4" width="86" height="42" fill="#167a4f"/>
<g font-weight="700" style="font-size:17px" text-anchor="middle"><text x="306" y="31" style="fill:#fff">Train 70%</text><text x="703" y="31">Validation 20%</text><text x="837" y="31" style="fill:#fff">Test 10%</text></g>
</svg>

<div class="rule-row"><h2>Divide</h2><div><b>Keep frames of one video in one split</b><br>Similar frames in both train and test make the score look too good. Same for one person, place or day</div><div><b>Split first, then augment</b><br>Otherwise copies of one image end up in both train and test</div></div>
<div class="rule-row" v-click="1"><h2>Check</h2><div><b>The test set looks like real use</b><br>If it will run at night, test on night images</div><div><b>Every class is in every split</b><br>Especially the rare ones</div></div>
<div class="rule-row" v-click="2"><h2>Use</h2><div><b>Validation for decisions, test once</b><br>Tune on the test set and it is no longer a test</div><div><b>Freeze the test set</b><br>If it changes, old and new scores can’t be compared</div></div>

<!--
**Time: 1.5 min (8:00 to 9:30)**

- 70/20/10 is a good start. With very large datasets, validation and test can be a smaller share.
- Video frames, example: a 10-second video at 30 fps gives 300 almost identical images. Split them randomly, and nearly every test image has a twin in the training set. The model only has to remember it, so the score looks great and then drops on a new video. This is called data leakage.
- Augmenting before splitting is the same mistake: copies of one image end up on both sides.
- [click] A random split can leave a rare class out of the test set completely. Count the classes in every split.
- [click] Every decision based on a score makes that score a little too optimistic. Keep one set that you never used for decisions.

**Ask the audience:** You have 1,000 photos of 50 people and want to detect hand gestures. How do you split them?
Expected answer: by person, for example 35 people for training, 10 for validation and 5 for testing. Otherwise you test on hands the model already knows.
-->

---

# Roboflow: label, version and share data in the browser

<div class="cols">
<div>

## What you can do

- Upload images and video, label together
- Freeze a dataset as a **version**, so every experiment is repeatable
- Resize, augment and split on export
- Export for YOLO, COCO and other formats

</div>
<div>

## Roboflow Universe

- More than 1 million public datasets
- Search, look at the labels, then **fork** one into your workspace
- Check the license, the task type and the label quality first

</div>
</div>

<div v-click class="mt-6 p-4" style="background:var(--soft)">

**A good choice for your research projects:** nothing to install. Just remember that your images are stored in their cloud, and new projects are **public by default**.

</div>

<div class="source"><a href="https://roboflow.com" target="_blank">roboflow.com</a> and <a href="https://universe.roboflow.com" target="_blank">universe.roboflow.com</a></div>

<!--
**Time: 1.5 min (9:30 to 11:00)**

- I recommend it for labeling the data in your own research projects. Training comes later, with a different tool.
- Versions matter most. "Which data did this model see?" must have an answer.
- Universe: forking gives you your own copy that you can fix and extend.
- Always check the task type. Some datasets have no boxes, only one label per image, so you cannot train a detector with them.
- [click] You can make a project private, but you must choose that when you create it. Never upload private or medical images to a public project.
- You cannot simply install the labeling tool on your own machine. If your data must stay with you, use the tool on the next slide.
-->

---

# Label Studio: open source, on your own machine

```bash
docker run -it -p 8080:8080 -v $(pwd)/mydata:/label-studio/data heartexlabs/label-studio:latest
```

Then open `http://localhost:8080`. Your images and labels stay in `./mydata`.

<div class="cols mt-6">
<div>

## What it offers

- Boxes, polygons, masks, keypoints
- Also text, audio, video and time series
- Export to COCO, YOLO, Pascal VOC, JSON
- Plug in your own model to pre-label

</div>
<div>

## Compared with Roboflow

| | Roboflow | Label Studio |
|---|---|---|
| Runs | their cloud | your machine |
| Data types | images, video | almost anything |
| Public datasets | yes | no |

</div>
</div>

<div class="source"><a href="https://labelstud.io/guide" target="_blank">labelstud.io/guide</a>, Apache 2.0 license.</div>

<!--
**Time: 1.5 min (11:00 to 12:30)**

- One command and you have a labeling server. Apache 2.0 license.
- The main difference is where the data lives. Hospital, factory or student data often may not leave the building.
- The price of that: you do backups, updates and user accounts yourself.
- Pre-labeling works through an "ML backend": a small web server around your model.
-->

---

# Let a big model draw the first labels

<div class="cols wide-left">
<div>

```python {all|9|10|all}
from pathlib import Path
from ultralytics.models.sam import SAM3SemanticPredictor

sam = SAM3SemanticPredictor(overrides=dict(
    task="segment", mode="predict", model="sam3.pt"))

for img in Path("images").glob("*.jpg"):
    sam.set_image(str(img))
    result = sam(text=["beetle", "flower"])[0]
    result.save_txt(f"labels/{img.stem}.txt")
```

Writes a YOLO polygon label file for every image with a match.

<p v-click="4" class="!mt-5">Your job changes from <b>drawing</b> labels to <b>checking</b> them.</p>

</div>
<div>

## Segment Anything (SAM)

| | You give it | You get |
|---|---|---|
| **SAM&nbsp;2** | a click, or a rough box or mask | the exact outline of that object |
| **SAM&nbsp;3** | also text: "beetle" | the outlines of all beetles |

<p v-click="3" class="!mt-6"><b class="pred">Catch:</b> it works best with short, simple names. "Scratch type B" means nothing to it.</p>

</div>
</div>

<div class="source"><a href="https://docs.ultralytics.com/models/sam-2/" target="_blank">docs.ultralytics.com/models/sam-2</a> and <a href="https://docs.ultralytics.com/models/sam-3/" target="_blank">/models/sam-3</a></div>

<!--
**Time: 1.5 min (12:30 to 14:00)**

- SAM = Segment Anything Model. What you give it is only a rough hint, called a prompt: "this object here". What you get is the exact outline. SAM 2 knows where objects end, but not what they are called. SAM 3 also understands text, so it finds every object that matches a name.
- [click] You write the class names. The order gives the class numbers: beetle is 0, flower is 1. Use the same order in data.yaml.
- [click] Each outline is saved in YOLO format. An image with no match gets no file, and YOLO treats it as an empty image. Running the script twice adds the labels twice, so delete the old folder first.
- [click] Try the names on 20 images first. If the text does not work, give it a few example boxes, or label a few hundred images yourself, train a small model and let it label the rest.
- If they ask "why train YOLO if SAM 3 finds everything?": SAM 3 is 3.45 GB and needs about 30 ms per image on a data center GPU. It is for labeling. The small model is for running.
- [click] Always review. A systematic mistake of the big model becomes a systematic mistake of yours.
- SAM 3 weights need an access request on Hugging Face.
-->

---

# COCO: one format that everyone can read

<div class="cols">
<div>

## The truth: `annotations`

```json
{
  "image_id": 42,
  "category_id": 3,
  "bbox": [100, 120, 200, 160],
  "area": 32000,
  "segmentation": [[100, 120, "..."]],
  "iscrowd": 0
}
```

</div>
<div>

## The model's answer: `results`

```json
{
  "image_id": 42,
  "category_id": 3,
  "bbox": [104.2, 118.9, 195.0, 163.1],
  "score": 0.91
}
```

Same IDs on both sides, so one evaluation tool can score any model.

</div>
</div>

<div v-click class="mt-4">

| The same box in a 640 × 480 image | Numbers |
|---|---|
| COCO: left, top, width, height in pixels | `100 120 200 160` |
| YOLO: center x, center y, width, height, divided by image size | `0.3125 0.4167 0.3125 0.3333` |

</div>

<div class="source">cocodataset.org, <a href="https://cocodataset.org/#format-data" target="_blank">data format</a> and <a href="https://cocodataset.org/#format-results" target="_blank">results format</a>. Values are an example.</div>

<!--
**Time: 2 min (14:00 to 16:00)**

- COCO is a dataset, a file format and an evaluation standard. People mix these up.
- A full file has the lists images, annotations and categories, linked by IDs.
- Left has no score, because humans labeled it. Right has a score, because the model is never fully sure.
- Why it matters: papers report COCO numbers, so you can compare models that were never run by the same people.
- [click] Same box, different numbers. Mixing up formats gives no error, just a model that learns nothing.

**Ask the audience:** You read a COCO box as x1, y1, x2, y2. What goes wrong here?
Expected answer: 100, 120, 200, 160 is still a valid box, only much too small. No crash. That is why you always draw a few labels before training.
-->

---

# Ultralytics YOLO: one library for the whole loop

<div class="cols">
<div>

## Tasks

| | You get |
|---|---|
| Detect | boxes |
| Segment | masks per object |
| Semantic | class per pixel |
| Classify | one label |
| Pose | keypoints |
| OBB | rotated boxes |
| Depth | distance per pixel |

</div>
<div>

## Modes

| | |
|---|---|
| `train` | fine-tune on your data |
| `val` | measure mAP |
| `predict` | run on images, video, webcam |
| `track` | follow objects over time |
| `export` | ONNX, TensorRT, CoreML and more |
| `benchmark` | compare exported formats |

</div>
</div>

<p v-click class="!mt-4">It all runs on your own computer. The license is <b>AGPL-3.0</b>: fine for coursework, read it before you build a product.</p>

<!--
**Time: 1 min (16:00 to 17:00)**

- Do not read the tables. Point at detect, train, val and export: these are our path today.
- YOLO26 comes in five sizes, n, s, m, l and x. Start with n: if the pipeline is broken, find out quickly.
- [click] There is a cloud platform too. Nothing in this lecture needs it.
- AGPL: if you offer a service built on it, you must publish your source code or buy a license.
-->

---

# Training takes a few lines

<div class="cols wide-left">
<div>

```python {1-8|10-11|13-14|all}
from roboflow import Roboflow
from ultralytics import YOLO

rf = Roboflow(api_key="...")
project = rf.workspace("roboflow-58fyf").project(
    "rock-paper-scissors-sxsw")
dataset = project.version(14).download("yolov11")
data = dataset.location + "/data.yaml"

model = YOLO("yolo26n.pt")  # pretrained on COCO
model.train(data=data, epochs=50, imgsz=640, device=0)

metrics = model.val(data=data, split="test")
print(metrics.box.map50, metrics.box.map)
```

</div>
<div>

`data.yaml` connects the two tools:

```yaml
train: ../train/images
val: ../valid/images
test: ../test/images
names:
  - Paper
  - Rock
  - Scissors
```

You get `best.pt`, `results.csv`, loss curves and a confusion matrix.

</div>
</div>

<p v-click="3" class="!mt-5">We start from <b>pretrained</b> weights. The network already knows edges, textures and shapes.</p>

<!--
**Time: 1.5 min (17:00 to 18:30)**

- The example is a public dataset from Roboflow Universe: 3,129 images of hands showing rock, paper or scissors, with boxes.
- First block: Roboflow gives us a folder with images, label files and data.yaml.
- [click] Second block: load a small pretrained model and train it.
- [click] Third block: measure on the test split, which the model has never seen.
- [click] This is transfer learning. Training from zero needs far more images.
- Use the validation split for decisions and the test split once, at the end.

**If they ask about imgsz:**
- Images can be any size, even mixed. Each one is scaled to fit in a 640 × 640 square, keeps its proportions, and the rest is filled with gray. This is called letterboxing. The boxes are adjusted automatically.
- Example: 1920 × 1080 becomes 640 × 360 plus gray.
- The catch is small objects: a beetle 15 pixels wide becomes 5 pixels. Use a larger imgsz, such as 1280 (four times the pixels, so slower and more memory), or cut the image into tiles.
- Use the same imgsz for training and for running the model.
-->

---

# Rules of thumb for training

<div class="rule-row mt-4"><h2>Augment</h2><div><b>Augment in one place only</b><br>Roboflow or Ultralytics, not both. Ultralytics already does it by default</div><div><b>Augment only the training images</b><br>And only in ways that could really happen</div></div>
<div class="rule-row" v-click="1"><h2>Image size</h2><div><b>Same <code>imgsz</code> for training and inference</b><br>Otherwise objects have a different size than the model learned</div><div><b>Small objects need more pixels</b><br>Use a larger <code>imgsz</code>, or cut the image into tiles</div></div>
<div class="rule-row" v-click="2"><h2>Start</h2><div><b>Start with a small pretrained model</b><br>Go bigger only when the small one is not good enough</div><div><b>Look at the first training batch</b><br>Wrong boxes in <code>train_batch0.jpg</code>? Stop and fix the data</div></div>
<div class="rule-row" v-click="3"><h2>Improve</h2><div><b>Change one thing at a time</b><br>Otherwise you don’t know what helped</div><div><b>Stop when validation stops improving</b><br>Set <code>patience=20</code> and it stops by itself</div></div>

<!--
**Time: 1.5 min (18:30 to 20:00)**

- Say one rule per row, they can read the rest.
- Augmenting twice gives strange images, and you lose track of what the model saw. Flip, color, scale and mosaic are already on in Ultralytics. Rotation and vertical flip are off: turn them on for drone images, which have no "up", but not for street scenes.
- Validation and test must look like reality, so they are never augmented.
- [click] Image size: if you train at 640 and run at 1280, every object looks twice as big to the model.
- [click] A small model trains fast, so you find data problems early. train_batch0.jpg shows the images exactly as the model sees them, with the boxes drawn on top.
- [click] patience=20 means: stop after 20 epochs without improvement. The default is 100, so with 50 epochs it never stops early. You always keep best.pt, the best epoch on validation.

**Ask the audience:** When does a horizontal flip destroy the label?
Expected answer: text, traffic signs with arrows, left hand versus right hand. For rock, paper, scissors it is fine.
-->

---

# IoU: how well do two boxes overlap?

<div class="cols">
<svg viewBox="0 0 400 350" class="w-full">
<rect x="40" y="30" width="230" height="230" fill="#167a4f" fill-opacity=".15" stroke="#167a4f" stroke-width="4"/>
<rect x="86" y="76" width="230" height="230" fill="#c8421b" fill-opacity=".12" stroke="#c8421b" stroke-width="4"/>
<g v-click="1"><rect x="86" y="76" width="184" height="184" fill="#14213d" fill-opacity=".75"/><text x="178" y="177" font-weight="700" text-anchor="middle" style="font-size:26px;fill:#fff">8 × 8 = 64</text></g>
<text x="40" y="20" font-weight="700" style="font-size:17px;fill:#167a4f">Ground truth, 10 × 10</text>
<text x="316" y="332" font-weight="700" text-anchor="end" style="font-size:17px;fill:#c8421b">Prediction, 10 × 10</text>
</svg>
<div>

$$\text{IoU} = \frac{\text{intersection}}{\text{union}}$$

The prediction is moved by 2 to the right and 2 down.

<div v-click="2" class="mt-6">

$$\text{IoU} = \frac{64}{100 + 100 - 64} = \frac{64}{136} \approx 0.47$$

</div>

<p v-click="3" class="!mt-6">A detection usually counts as correct from <b>IoU 0.5</b>.<br>This one <b class="pred">fails</b>.</p>

</div>
</div>

<!--
**Time: 1.5 min (20:00 to 21:30)**

- Every detection metric starts here. We need a number for "is this box right?".
- 1 means identical, 0 means no overlap.

**Ask the audience before clicking:** What is the IoU here? Expect guesses that are too high.

- [click] The intersection is 8 by 8.
- [click] Add both areas and subtract the overlap, because it was counted twice. 0.47.
- [click] IoU is strict. It looks close to us and still fails at 0.5.
- For small objects a shift of a few pixels is enough to fail. Think of the beetles.
-->

---

# Precision and recall: two ways to be wrong

<svg viewBox="0 0 880 188" class="w-full">
<rect width="880" height="132" fill="#e6eaf0"/>
<path d="M147 0V132M293 0V132M440 0V132M587 0V132M733 0V132" stroke="#fff" stroke-width="4"/>
<g transform="translate(27 50)"><rect width="92" height="48" rx="13" fill="#566072"/><rect x="20" y="6" width="14" height="36" rx="4" fill="#cfd6e0"/><rect x="64" y="7" width="10" height="34" rx="4" fill="#cfd6e0"/></g>
<rect x="17" y="40" width="112" height="68" fill="none" stroke="#167a4f" stroke-width="4"/><rect x="15" y="16" width="72" height="24" fill="#167a4f"/><text x="21" y="33" font-weight="700" style="font-size:15px;fill:#fff">car 0.95</text>
<text x="73" y="156" text-anchor="middle" font-weight="700" style="font-size:17px;fill:#167a4f">True positive</text><text x="73" y="178" text-anchor="middle" style="font-size:16px">found, correct</text>
<g transform="translate(174 50)"><rect width="92" height="48" rx="13" fill="#566072"/><rect x="20" y="6" width="14" height="36" rx="4" fill="#cfd6e0"/><rect x="64" y="7" width="10" height="34" rx="4" fill="#cfd6e0"/></g>
<rect x="164" y="40" width="112" height="68" fill="none" stroke="#167a4f" stroke-width="4"/><rect x="162" y="16" width="72" height="24" fill="#167a4f"/><text x="168" y="33" font-weight="700" style="font-size:15px;fill:#fff">car 0.90</text>
<text x="220" y="156" text-anchor="middle" font-weight="700" style="font-size:17px;fill:#167a4f">True positive</text><text x="220" y="178" text-anchor="middle" style="font-size:16px">found, correct</text>
<g fill="#7fa88b"><circle cx="349" cy="78" r="19"/><circle cx="385" cy="79" r="18"/><circle cx="367" cy="67" r="20"/></g>
<rect x="311" y="40" width="112" height="68" fill="none" stroke="#c8421b" stroke-width="4"/><rect x="309" y="16" width="72" height="24" fill="#c8421b"/><text x="315" y="33" font-weight="700" style="font-size:15px;fill:#fff">car 0.60</text>
<text x="367" y="156" text-anchor="middle" font-weight="700" style="font-size:17px;fill:#c8421b">False positive</text><text x="367" y="178" text-anchor="middle" style="font-size:16px">a bush</text>
<g transform="translate(467 50)"><rect width="92" height="48" rx="13" fill="#566072"/><rect x="20" y="6" width="14" height="36" rx="4" fill="#cfd6e0"/><rect x="64" y="7" width="10" height="34" rx="4" fill="#cfd6e0"/></g>
<rect x="457" y="40" width="112" height="68" fill="none" stroke="#167a4f" stroke-width="4"/><rect x="455" y="16" width="72" height="24" fill="#167a4f"/><text x="461" y="33" font-weight="700" style="font-size:15px;fill:#fff">car 0.40</text>
<text x="513" y="156" text-anchor="middle" font-weight="700" style="font-size:17px;fill:#167a4f">True positive</text><text x="513" y="178" text-anchor="middle" style="font-size:16px">found, correct</text>
<path d="M616 88L634 54L704 62L690 96z" fill="#a9b2c0"/>
<rect x="604" y="40" width="112" height="68" fill="none" stroke="#c8421b" stroke-width="4"/><rect x="602" y="16" width="72" height="24" fill="#c8421b"/><text x="608" y="33" font-weight="700" style="font-size:15px;fill:#fff">car 0.20</text>
<text x="660" y="156" text-anchor="middle" font-weight="700" style="font-size:17px;fill:#c8421b">False positive</text><text x="660" y="178" text-anchor="middle" style="font-size:16px">a shadow</text>
<g transform="translate(761 50)"><rect width="92" height="48" rx="13" fill="#566072"/><rect x="20" y="6" width="14" height="36" rx="4" fill="#cfd6e0"/><rect x="64" y="7" width="10" height="34" rx="4" fill="#cfd6e0"/></g>
<rect x="751" y="40" width="112" height="68" fill="none" stroke="#c8421b" stroke-width="4" stroke-dasharray="8 6"/>
<text x="807" y="156" text-anchor="middle" font-weight="700" style="font-size:17px;fill:#c8421b">False negative</text><text x="807" y="178" text-anchor="middle" style="font-size:16px">a missed car</text>
</svg>

<div class="cols mt-3">
<div v-click>

## Precision
Of the boxes I drew, how many are right?

$$\frac{TP}{TP + FP} = \frac{3}{5} = 0.60$$

</div>
<div v-click>

## Recall
Of the real cars, how many did I find?

$$\frac{TP}{TP + FN} = \frac{3}{4} = 0.75$$

</div>
</div>

<p v-click class="!mt-3">Keep only boxes with <b>confidence above 0.8</b>: both false alarms are gone, but you miss one more car.</p>

<!--
**Time: 2 min (21:30 to 23:30)**

- A parking lot from above: 4 real cars, the model draws 5 boxes, 3 of them are correct. The number on each box is its confidence.
- [click] Precision: can I trust the boxes?
- [click] Recall: did I miss anything?
- There are no true negatives here. "Background without a box" cannot be counted, so accuracy makes no sense for detection.
- [click] The confidence threshold is the lowest confidence we accept. Above 0.8 only two boxes stay, both correct: precision is 2 of 2 = 1.0, recall is 2 of 4 = 0.5. So the threshold trades one for the other, and neither number means anything alone.

**Ask the audience:** A model finds 9 of 10 tumors but raises 50 false alarms. Good or bad?
Expected answer: it depends. Recall is 90%, precision is 9 out of 59, about 15%. Fine as a first check that a doctor reviews, bad as an automatic decision. The use case decides, not the metric.
-->

---

# mAP@50: one number for all thresholds and classes

<div class="cols">
<svg viewBox="0 0 450 350" class="w-full">
<path d="M60 48H205C240 50 262 95 304 145V290H60z" fill="#167a4f" fill-opacity=".18" v-click="1"/>
<path d="M60 48H205C240 50 262 95 304 145V290" fill="none" stroke="#167a4f" stroke-width="4"/>
<path d="M60 25V290H400" fill="none" stroke="#14213d" stroke-width="2"/>
<g style="font-size:16px"><text x="222" y="338" text-anchor="middle">Recall</text><text transform="translate(14 160) rotate(-90)" text-anchor="middle">Precision</text><text x="48" y="52" text-anchor="end">1</text><text x="385" y="312" text-anchor="middle">1</text><text x="48" y="312">0</text><text x="48" y="150" text-anchor="end">0.6</text><text x="304" y="312" text-anchor="middle">0.75</text><text x="222" y="312" text-anchor="middle">0.5</text></g>
<path d="M60 145H304M222 52V290" stroke="#14213d" stroke-width="1.5" stroke-dasharray="5 5"/>
<g style="font-size:15px" text-anchor="end"><circle cx="222" cy="52" r="6" fill="#14213d"/><text x="212" y="82" font-weight="700">confidence &gt; 0.8</text>
<circle cx="304" cy="145" r="6" fill="#14213d"/><text x="316" y="150" text-anchor="start" font-weight="700">confidence &gt; 0.1</text></g>
<text v-click="1" x="141" y="212" font-weight="700" text-anchor="middle" style="font-size:24px;fill:#167a4f">AP =<tspan x="141" dy="28">this area</tspan></text>
</svg>
<div>

<ol>
<li>Try every confidence threshold and draw the curve.</li>
<li v-click="1">The area under it is the <b>average precision</b> (AP) of one class.</li>
<li v-click="2">The <b>mean</b> over all classes is <b>mAP</b>.</li>
</ol>

<div v-click="2" class="mt-4">

| Class | AP |
|---|---|
| Car | 0.70 |
| Truck | 0.84 |
| Bike | 0.62 |
| **mAP@50** | **0.72** |

</div>

<p v-click="3" class="!mt-4"><b>@50</b> means a box counts as correct from IoU 0.5.</p>

</div>
</div>

<div class="source">Curve and class values are made up for illustration.</div>

<!--
**Time: 1.5 min (23:30 to 25:00)**

- Last slide: every threshold gives a different precision and recall. Which one should we report? All of them.
- The two dots are the parking lot again. Confidence above 0.8: precision 1.0, recall 0.5. Confidence above 0.1: precision 0.6, recall 0.75. Every other threshold gives another point.
- The curve stops at recall 0.75, because one car is never found, at any threshold.
- [click] A perfect detector fills the whole square, so AP is 1.
- [click] Always look at the per-class values. A good mean can hide one terrible class.
- [click] The 50 has nothing to do with the confidence threshold. It is the IoU from two slides ago.
- For reference: the Universe page for our dataset reports 95.7% mAP@50, 95.3% precision and 93.0% recall for its model.
-->

---

# mAP@50:95 also rewards precise boxes

<div class="cols wide-left">
<div>

<svg viewBox="0 0 520 285" class="w-full">
<g fill="#167a4f"><rect x="10" y="39" width="42" height="191"/></g>
<g fill="#8d99a9"><rect x="61" y="42" width="42" height="188"/><rect x="112" y="44" width="42" height="186"/><rect x="163" y="50" width="42" height="180"/><rect x="214" y="58" width="42" height="172"/><rect x="265" y="71" width="42" height="159"/><rect x="316" y="92" width="42" height="138"/><rect x="367" y="121" width="42" height="109"/><rect x="418" y="161" width="42" height="69"/><rect x="469" y="209" width="42" height="21"/></g>
<path d="M5 230H516" stroke="#14213d" stroke-width="2"/>
<g style="font-size:14px" text-anchor="middle"><text x="31" y="32" font-weight="700">.72</text><text x="82" y="35">.71</text><text x="133" y="37">.70</text><text x="184" y="43">.68</text><text x="235" y="51">.65</text><text x="286" y="64">.60</text><text x="337" y="85">.52</text><text x="388" y="114">.41</text><text x="439" y="154">.26</text><text x="490" y="202">.08</text>
<text x="31" y="250">.50</text><text x="82" y="250">.55</text><text x="133" y="250">.60</text><text x="184" y="250">.65</text><text x="235" y="250">.70</text><text x="286" y="250">.75</text><text x="337" y="250">.80</text><text x="388" y="250">.85</text><text x="439" y="250">.90</text><text x="490" y="250">.95</text></g>
<text style="font-size:15px" x="260" y="276" text-anchor="middle">IoU needed to count as correct</text>
</svg>

<p v-click="1">Average of all ten bars: <b>mAP@50:95 = 0.53</b>, while mAP@50 = 0.72.</p>

</div>
<div v-click="2">

## Which sizes does it miss?

<svg viewBox="0 0 300 130" class="w-full"><g fill="none" stroke="#167a4f" stroke-width="3"><rect x="5" y="76" width="32" height="32"/><rect x="80" y="12" width="96" height="96"/></g><g style="font-size:15px"><text x="5" y="128">32 px</text><text x="80" y="128">96 px</text></g></svg>

| | Object area |
|---|---|
| **small** | below 32² px |
| **medium** | 32² to 96² px |
| **large** | above 96² px |

In Ultralytics: `model.val(save_json=True)`

</div>
</div>

<div class="source"><a href="https://cocodataset.org/#detection-eval" target="_blank">COCO detection evaluation</a>, cocodataset.org. Bar values are made up for illustration.</div>

<!--
**Time: 1.5 min (25:00 to 26:30)**

- mAP@50 asks: did you roughly find it? mAP@50:95 asks: did you find it precisely?
- We repeat the calculation for ten IoU limits, from 0.50 to 0.95 in steps of 0.05.
- [click] This is the main COCO metric. When someone says just "mAP", ask which one.
- High mAP@50 but low mAP@50:95 means that boxes are found but sloppy. Check the labels, or try a larger image size.
- [click] The same score split by object size. A good total can hide that small objects are missed.
- About 41% of the objects in COCO are small.
-->

---

# TensorBoard: watch the training while it runs

<div class="cols">
<div>

```bash
pip install ultralytics tensorboard
yolo settings tensorboard=True  # default: off

yolo train model=yolo26n.pt data=data.yaml
tensorboard --logdir runs
```

Open `http://localhost:6006`

- Training and validation loss
- Precision, recall and mAP per epoch
- Learning rate
- All your runs on one chart

</div>
<div>

<svg viewBox="0 0 400 290" class="w-full">
<rect v-click="1" x="190" y="20" width="195" height="220" fill="#c8421b" opacity=".08"/>
<path d="M40 20V240H390" fill="none" stroke="#14213d" stroke-width="2"/>
<path d="M45 45C80 130 130 175 200 195S330 218 385 222" fill="none" stroke="#14213d" stroke-width="4"/>
<path d="M45 35C80 110 130 150 190 155S320 125 385 85" fill="none" stroke="#c8421b" stroke-width="4"/>
<g style="font-size:16px"><text x="215" y="265" text-anchor="middle">Epochs</text><text transform="translate(25 130) rotate(-90)" text-anchor="middle">Loss</text><text x="255" y="235" font-weight="700">training</text><text x="255" y="105" font-weight="700" style="fill:#c8421b">validation</text></g>
</svg>

<p v-click="1"><b class="pred">Overfitting:</b> training still improves, validation gets worse. You want the weights from before this point.</p>

</div>
</div>

<div class="source"><a href="https://docs.ultralytics.com/integrations/tensorboard/" target="_blank">docs.ultralytics.com/integrations/tensorboard</a>. The curves are a sketch.</div>

<!--
**Time: 1 min (26:30 to 27:30)**

- Never train blind. A look at the curves can save you hours of GPU time.
- TensorBoard is the classic tool, it is free and runs locally. Weights & Biases and ClearML are alternatives you may meet at work.
- Comparing runs is the real value: change one thing at a time and see what it did.
- [click] Ultralytics already saves the best weights as best.pt and can stop early with the patience setting.
-->

---

# Let the computer search for good settings

<div class="cols wide-left">
<div>

**Hyperparameters** are the settings you choose and the network does not learn: learning rate, loss weights, augmentation.

```python
# pip install ultralytics "ray[tune]" optuna
model = YOLO("yolo26n.pt")

results = model.tune(
    data="data.yaml",
    use_ray=True,
    iterations=20,      # number of trials
    epochs=100,
    optimizer="AdamW",  # "auto" ignores the tuned lr0
)
```

</div>
<div>

## How it works

1. Pick settings
2. Train with them, that is one **trial**
3. Look at the score, pick better settings
4. Repeat, keep the best

<p v-click class="!mt-6"><b>Do this last.</b> Better labels, more epochs or a bigger model usually help more. Expect about 0.5 to 2 points of mAP.</p>

</div>
</div>

<div class="source"><a href="https://docs.ultralytics.com/integrations/ray-tune/" target="_blank">docs.ultralytics.com/integrations/ray-tune</a>. The expected gain is from the <a href="https://github.com/ultralytics/skills/blob/main/plugins/yolo/skills/yolo-tuning/SKILL.md" target="_blank">Ultralytics YOLO skill</a>.</div>

<!--
**Time: 1.5 min (27:30 to 29:00)**

- Why it matters: a bad learning rate can ruin a good model and good data. Guessing by hand does not scale.
- Ray Tune is a general library, so it works with any framework, not only YOLO.
- Optuna picks the next settings based on past results, so it is smarter than trying random values.
- Default search space: 26 values, more than half of them about augmentation.
- [click] 20 trials are 20 trainings. Search with a small model, then train the final one properly.
- We choose settings on validation data, so the final score must come from the test data.
-->

---

# The simple way to serve a model

<div class="cols wide-left">
<div>

```python {5-6|8-11|12-17|all}
from fastapi import FastAPI, UploadFile
from PIL import Image
from ultralytics import YOLO

app = FastAPI()
model = YOLO("best.pt")

@app.post("/predict")
async def predict(file: UploadFile):  # one at a time
    image = Image.open(file.file).convert("RGB")
    result = model(image, imgsz=640)[0]  # resizes it
    b = result.boxes
    return [
        {"name": result.names[int(cls)],
         "confidence": float(conf), "box": box.tolist()}
        for box, conf, cls in zip(b.xyxy, b.conf, b.cls)
    ]
```

</div>
<div>

## Good
Ultralytics resizes the image, removes duplicate boxes, and scales the boxes back to the original size.

<div v-click="3">

## Not so good
`import ultralytics` also brings in **PyTorch**, a full training framework.

A server only needs to multiply matrices, quickly.

</div>

</div>
</div>

<!--
**Time: 1.5 min (29:00 to 30:30)**

- Load the model once at startup, never inside the request.
- [click] The user sends an image of any size, we open it and run the model. We do not resize it ourselves: the model call scales it to fit 640, pads it with gray, and returns boxes for the original image. 640 is the size we trained with. Without imgsz, best.pt remembers its training size, but writing it makes the rule visible.
- [click] We return JSON, so any website or phone app can use it.
- Start it with: uvicorn app:app. FastAPI also needs python-multipart for uploads.
- Why async here: one Ultralytics model should not be used by several threads at once. This handles one image after another.
- [click] For a demo or a student project this is completely fine. The cost is a large install, slow startup and more things to update.
- This is a demo server: no login, no size limit. Do not put it on the open internet.
-->

---

# ONNX Runtime: train anywhere, run anywhere

<svg viewBox="0 0 880 185" class="w-full">
<defs><marker id="b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#14213d"/></marker></defs>
<g fill="#eef2f7" stroke="#14213d" stroke-width="2"><rect x="5" y="10" width="190" height="42"/><rect x="5" y="70" width="190" height="42"/><rect x="5" y="130" width="190" height="42"/><rect x="630" y="10" width="245" height="42"/><rect x="630" y="70" width="245" height="42"/><rect x="630" y="130" width="245" height="42"/></g>
<rect x="310" y="55" width="205" height="72" fill="#14213d"/>
<g style="font-size:17px" text-anchor="middle"><text x="100" y="37">PyTorch</text><text x="100" y="97">TensorFlow, Keras</text><text x="100" y="157">scikit-learn</text><text x="412" y="98" font-weight="700" style="font-size:21px;fill:#fff">model.onnx</text><text x="752" y="37">NVIDIA: CUDA, TensorRT</text><text x="752" y="97">CPU, Intel OpenVINO</text><text x="752" y="157">Phone, browser</text></g>
<g stroke="#14213d" stroke-width="2" marker-end="url(#b)"><path d="M197 31L306 78"/><path d="M197 91H306"/><path d="M197 151L306 104"/><path d="M517 78L626 31"/><path d="M517 91H626"/><path d="M517 104L626 151"/></g>
</svg>

```bash
yolo export model=best.pt format=onnx imgsz=640 nms=False
```

<v-clicks>

- **Execution providers**: list your hardware in order, it uses the first that works
- **Graph optimization**: simplifies the network when it loads
- **Smaller numbers**: float16 or 8-bit weights, for speed and size
- **Many languages**: Python, C++, C#, Java, JavaScript

</v-clicks>

<div class="source"><a href="https://onnxruntime.ai/docs/" target="_blank">onnxruntime.ai/docs</a> and <a href="https://docs.ultralytics.com/integrations/onnx/" target="_blank">docs.ultralytics.com/integrations/onnx</a></div>

<!--
**Time: 1.5 min (30:30 to 32:00)**

- ONNX is the file format: the network as a graph plus its weights. ONNX Runtime is the program that runs it.
- Compare it with PDF: you write in any editor, everyone can open the result.
- nms=False selects the YOLO26 head without duplicate boxes, so our server code stays short. It costs a little accuracy: 40.1 instead of 40.9 mAP for the nano model.
- [click] Providers: CUDA first, CPU as a fallback.
- [click] For example, it merges several operations into one.
- [click] 8-bit can lose accuracy. Always measure mAP again after converting.
- [click] Train in Python, run inside a C++ or phone app.
-->

---

# The production way: no PyTorch on the server

<div class="cols" style="gap:18px">
<div>

```python
import ast
import numpy as np
import onnxruntime as ort
from fastapi import FastAPI, UploadFile
from PIL import Image

ort.preload_dlls()  # CUDA libraries from pip
session = ort.InferenceSession("best.onnx", providers=[
    "CUDAExecutionProvider", "CPUExecutionProvider"])
meta = session.get_modelmeta().custom_metadata_map
NAMES = ast.literal_eval(meta["names"])

def preprocess(image, size=640):
    scale = size / max(image.size)
    w, h = [round(v * scale) for v in image.size]
    canvas = Image.new("RGB", (size, size), (114,) * 3)
    canvas.paste(image.resize((w, h)), (0, 0))
    x = np.asarray(canvas, dtype=np.float32) / 255
    return x.transpose(2, 0, 1)[None], scale
```

</div>
<div>

```python
app = FastAPI()

@app.post("/predict")
def predict(file: UploadFile, conf: float = 0.25):
    image = Image.open(file.file).convert("RGB")
    x, scale = preprocess(image)

    # rows of x1, y1, x2, y2, score, class
    rows = session.run(None, {"images": x})[0][0]
    rows = rows[rows[:, 4] > conf]

    return [
        {
            "name": NAMES[int(c)],
            "confidence": float(s),
            "box": [float(v / scale) for v in box],
        }
        for *box, s, c in rows
    ]
```

</div>
</div>

<p v-click class="text-[18px] !mt-2">You now do this yourself: resize, pad, scale to 0–1, put channels first, and scale the boxes back.</p>

<div class="source">pip install "onnxruntime-gpu[cuda,cudnn]" numpy pillow fastapi uvicorn python-multipart</div>

<style>
.slidev-layout { padding: 28px 36px; }
.slidev-layout pre.shiki, .slidev-layout .slidev-code { font-size: 12px !important; padding: 10px 12px !important; }
.source { left: 36px; font-family: Menlo, monospace; }
</style>

<!--
**Time: 2 min (32:00 to 34:00)**

- Same endpoint, same JSON as before. The client does not notice the change.
- Left side: load the model and prepare the image. Right side: run it and keep the confident boxes.
- Do not explain every line. Point at preprocess: resize without distortion, pad with gray, scale to 0-1, channels first.
- [click] This is where most deployment bugs live. If the model was great in training and is bad on the server, check preprocessing first.
- Check session.get_providers() at startup. If CUDA fails to load, it falls back to the CPU and is just slow.

**Ask the audience:** What happens if you forget to divide by 255?
Expected answer: no error. The input is 255 times too large and the predictions are nonsense. Silent bugs are the worst ones.
-->

---

# Which one should you use?

<div class="cols">
<div>

| | Ultralytics | ONNX Runtime |
|---|---|---|
| **Needs PyTorch** | yes | no |
| **Preprocessing** | included | you write it |
| **Languages** | Python | many |
| **Best for** | demos, research | production |

<p v-click="2" class="!mt-6">For an NVIDIA GPU, <b>both</b> need the driver and the CUDA libraries.</p>

</div>
<div>

<svg viewBox="0 0 420 250" class="w-full" v-click="1">
<text style="font-size:17px" x="0" y="18" font-weight="700">YOLO26m, milliseconds per image</text>
<g style="font-size:16px"><text x="0" y="62">PyTorch</text><text x="0" y="112">ONNX, 32-bit</text><text x="0" y="162">ONNX, 16-bit</text><text x="0" y="212">TensorRT, 16-bit</text></g>
<g fill="#8d99a9"><rect x="135" y="42" width="231" height="30"/><rect x="135" y="92" width="195" height="30"/><rect x="135" y="192" width="72" height="30"/></g><rect x="135" y="142" width="135" height="30" fill="#167a4f"/>
<g style="font-size:16px" font-weight="700"><text x="374" y="63">3.3</text><text x="338" y="113">2.8</text><text x="278" y="163">1.9</text><text x="215" y="213">1.0</text></g>
</svg>

</div>
</div>

<p v-click="3" class="!mt-4">Start simple. Switch when you can name the problem you are solving.</p>

<div class="source">Ultralytics benchmarks for <a href="https://docs.ultralytics.com/integrations/onnx/" target="_blank">ONNX</a> and <a href="https://docs.ultralytics.com/integrations/tensorrt/" target="_blank">TensorRT</a>, RTX PRO 6000, model time only. Your numbers will differ.</div>

<!--
**Time: 1 min (34:00 to 35:00)**

- [click] The model alone gets faster with every step. TensorRT is the fastest but is tied to NVIDIA and needs more setup.
- Our export is the 32-bit one. The 16-bit file needs quantize=16 at export and float16 input.
- In a real service, uploading and decoding the image often takes longer than the model. Measure before you optimize.
- [click] ONNX Runtime also runs without an NVIDIA GPU, for example on a CPU.
- [click] A simple version that works today beats a perfect one that never ships.
-->

---

# One camera, one day

<p class="text-[22px]">30 frames per second × 24 hours = <b>2,592,000 images</b></p>

<div class="cols mt-10">
<div v-click="1">

## Small detector, one GPU
<div class="big truth my-3">19 minutes</div>

YOLO26n needs 0.447 ms per image. The GPU is free for the rest of the day.

</div>
<div v-click="2">

## Vision LLM, cheapest Claude model
<div class="big pred my-3">$137 a day</div>

1.37 billion image tokens, before it writes a single word. That is about $50,000 a year.

</div>
</div>

<p v-click="3" class="!mt-10 text-[21px]">And you need an answer 30 times per second, even when the internet is down.</p>

<div class="source"><a href="https://docs.ultralytics.com/models/yolo26/" target="_blank">YOLO</a>: model time only, RTX PRO 6000 with TensorRT. LLM: Claude Haiku 5.5 at <a href="https://platform.claude.com/docs/en/about-claude/pricing" target="_blank">$0.10 per million input tokens</a>, <a href="https://platform.claude.com/docs/en/build-with-claude/vision" target="_blank">529 tokens per 640 × 640 image</a>, list price, December 2026.</div>

<!--
**Time: 2.5 min (35:00 to 37:30)**

**Ask the audience before the first click:** How long does one GPU need for a full day of video from one camera? Collect guesses: hours? days?

- [click] 2,592,000 times 0.447 ms is about 1,159 seconds, or 19 minutes. Decoding the video comes on top.
- So one GPU could in theory handle many cameras.
- [click] Same images with a vision language model: 529 tokens per image. The price per image is tiny, about 0.005 cents. The number of images is not.
- Be fair: batch processing halves the price, and nobody needs every frame. One frame per second would cost under $5 a day.
- [click] That is the real lesson: it depends on how often you ask and how fast you need the answer.
-->

---

# Big models teach, small models work

<svg viewBox="0 0 880 165" class="w-full">
<defs><marker id="d" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#14213d"/></marker></defs>
<rect x="5" y="25" width="190" height="70" fill="#14213d"/><g fill="#eef2f7" stroke="#14213d" stroke-width="2"><rect x="233" y="25" width="190" height="70"/><rect x="461" y="25" width="190" height="70"/></g><rect x="689" y="25" width="186" height="70" fill="#167a4f"/>
<g style="font-size:18px" font-weight="700" text-anchor="middle"><text x="100" y="56" style="fill:#fff">Big model</text><text x="100" y="80" style="font-size:16px;fill:#fff" font-weight="400">labels the images</text><text x="328" y="56">You</text><text style="font-size:16px" x="328" y="80" font-weight="400">check and correct</text><text x="556" y="56">Training</text><text style="font-size:16px" x="556" y="80" font-weight="400">small YOLO</text><text x="782" y="56" style="fill:#fff">Small model</text><text x="782" y="80" style="font-size:16px;fill:#fff" font-weight="400">runs on every frame</text></g>
<g stroke="#14213d" stroke-width="2.5" marker-end="url(#d)"><path d="M197 60H229"/><path d="M425 60H457"/><path d="M653 60H685"/></g>
<path d="M782 97V135H100V101" fill="none" stroke="#c8421b" stroke-width="2.5" marker-end="url(#d)"/><text x="440" y="158" text-anchor="middle" style="font-size:16px;fill:#c8421b">Only the difficult images go back</text>
</svg>

<div class="cols mt-5">
<div v-click>

## Ask an LLM when
- you have few images
- the question is open: "Is this situation dangerous?"
- you need a prototype today

</div>
<div v-click>

## Train a detector when
- you process every frame
- the classes are known and stay the same
- it must be fast, cheap or offline

</div>
</div>

<p v-click class="!mt-5 text-[21px]">LLMs did not replace small detectors. <b>They became their annotators.</b></p>

<!--
**Time: 2.5 min (37:30 to 40:00)**

- The surprise: big models make small models more useful, because labeling was always the expensive part.
- This closes the loop from the beginning of the lecture.
- [click] An LLM needs no training data and understands questions you did not plan for.
- [click] A detector gives the same kind of answer every time, in under a millisecond on a good GPU.
- [click] So yes, these models are still relevant. Your job is to know which one fits.

**Ask the audience:** A phone app must identify plants on a mountain with no signal. LLM or small model?
Expected answer: small model on the phone. You can still use a big one at home to label the training images.
-->

---

# Understanding the problem is a big part of solving it

<v-clicks>

- **Learn the basics and the math.** Don't be an import engineer or a vibe coder when the problem is serious.
- **Take your time.** That is how you build intuition.
- **Use LLMs to learn, not to finish faster.** Ask them questions, collect ideas, challenge their answers. Don't let them solve your assignments.
- **Start somewhere and don't give up.** The first solution is almost never the last one.
- **Read and code.** Reading expands what you know. Coding shows whether you understood it.
- **Read research papers.** The first one is slow. The tenth is not.

</v-clicks>

<style>
.slidev-layout li { font-size: 21px; margin: 13px 0; }
</style>

<!--
**Time: 2.5 min (40:00 to 42:30)**

- Speak freely here, this is the personal part.
- [click] Today you saw IoU, precision, recall and matrix shapes. The library hides them until something breaks.
- [click] The hours when you are stuck are the hours when you learn.
- [click] A good prompt: "Do not give me the solution. Ask me questions until I find my mistake."
- [click] My own path started with YOLOv3 in C++. Tell one short story about something that failed first.
- [click] Try to implement IoU and mAP yourself, in plain NumPy. It is one afternoon and you will never forget them.
- [click] Good first paper: the original YOLO paper from 2015. It is short and well written.
-->

---

# Where to go next

<div class="cols">
<div>

## Books, free as PDF

**Computer Vision: Algorithms and Applications**<br>Richard Szeliski, 2nd edition<br>
[szeliski.org/Book](https://szeliski.org/Book/)

**Computer Vision: Models, Learning, and Inference**<br>Simon Prince<br>
[udlbook.github.io/cvbook](https://udlbook.github.io/cvbook/)

</div>
<div>

## Documentation worth browsing

[docs.opencv.org/5.1.0](https://docs.opencv.org/5.1.0/)

[scikit-image.org/docs/stable](https://scikit-image.org/docs/stable/)

<h2 class="!mt-8">Know your tools</h2>

Python, C++, NumPy, PIL (Pillow), FastAPI, notebooks, uv, ruff, Docker

</div>
</div>

<p class="!mt-12 text-[30px] font-bold">Thank you. Questions?</p>

<p class="!mt-2"><a href="mailto:dushko.klincharov@codechem.com">dushko.klincharov@codechem.com</a> &nbsp;&nbsp; <a href="https://www.linkedin.com/in/dushko-klincharov/" target="_blank">linkedin.com/in/dushko-klincharov</a></p>

<!--
**Time: 1.5 min (42:30 to 44:00)**

- Szeliski is the broad overview, good for looking things up. Prince explains the math step by step.
- Tools: PIL opens and edits images (you install it as "pillow"), FastAPI turns a Python function into a web service, uv installs Python and packages, ruff checks and formats code, Docker makes it run on another machine too.
- Leave this slide up during questions, so people can take a photo.
- Offer the second part: the same pipeline live, with the rock-paper-scissors dataset.
-->
