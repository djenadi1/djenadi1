<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:16325c,100:2f6aa8&height=180&section=header&text=Mohammed%20Djenadi&fontColor=ffffff&fontSize=44&fontAlignY=36&desc=AI%20student%20at%20JKU%20Linz%20%C2%B7%20machine%20learning%20and%20computer%20vision&descAlignY=58&descSize=17" width="100%" alt="Mohammed Djenadi" />

<a href="https://www.linkedin.com/in/mohammeddjenadi/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://huggingface.co/Ab1231"><img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" /></a>
<a href="https://mohammed-djenadi.pages.dev"><img src="https://img.shields.io/badge/Portfolio-2f6aa8?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
<a href="mailto:djenadimohammed22@gmail.com"><img src="https://img.shields.io/badge/Email-16325c?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

</div>

### About me

I'm in the third semester of the BSc Artificial Intelligence at JKU Linz. I build machine learning projects from raw data to something people can try online, and I write down where they fail as well as where they work. I'm a member of the software and research team at Young AI Leaders Linz. I'm looking for an ML, computer vision or data internship or working student job in Austria.

### What I work with

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
<img src="https://img.shields.io/badge/XGBoost-1F6FB2?style=flat-square" alt="XGBoost" />
<img src="https://img.shields.io/badge/YOLO-0B23A9?style=flat-square&logo=ultralytics&logoColor=white" alt="Ultralytics YOLO" />
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" />
<img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face" />
<img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
<img src="https://img.shields.io/badge/Unreal%20Engine%205-0E1128?style=flat-square&logo=unrealengine&logoColor=white" alt="Unreal Engine 5" />
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
</p>

### Projects

| Project | What it does | Result |
|---|---|---|
| [Vehicle Speed Estimation](https://github.com/djenadi1/FULL-PROJECTS/tree/main/SPEEDESTIM) | Measures each car's speed from a fixed traffic camera with YOLO26-seg and a small transformer, trained on 150 freeway cameras I rendered in Unreal Engine 5. [Live app](https://full-projects-m83k4bjmaqgfwzqtsvssag.streamlit.app/) | 2.75 km/h mean error for nearby cars from a high camera |
| [Alpine Snow Depth Estimation](https://github.com/djenadi1/FULL-PROJECTS/tree/main/ASDE) | Corrects Depth Anything 3 in snow with LiDAR, trained on my own Unreal Engine 5 renders, and flies a simulated drone across a valley with no map | AbsRel 0.977 → 0.387 on renders |
| [SEMCHECK](https://github.com/djenadi1/FULL-PROJECTS/tree/main/SEMCHECK) | Finds the paragraph in a text that was written by someone else, using a style transformer and fine-tuned DeBERTa-v3. [Live app](https://semcheck-djenadi.streamlit.app/) | 92/100 on same-topic paragraphs (a topic-only model gets 51) |
| [Superstore Discount Optimiser](https://github.com/djenadi1/FULL-PROJECTS/tree/main/Superstore) | Cleans retail data in SQL and suggests discount ranges from a profit-class model. [Live app](https://djenadi1-full-projects-superstoreapp-nrbv0q.streamlit.app/) | 89.3% test accuracy |
| [TikTok AI Content Detector](https://github.com/djenadi1/FULL-PROJECTS/tree/main/Tiktok) | Flags AI-generated TikTok posts from metadata and captions, using a sample from a 99-million-post dataset | ROC-AUC 0.841 at the real 5.8% AI rate |
| [PCB Defect Detector](https://github.com/djenadi1/FULL-PROJECTS/tree/main/PCBD) | Finds 10 defect types on full circuit-board photos with tiled YOLO. [Live app](https://full-projects-fwgz2ytdquksf6mexeldqg.streamlit.app/) | mAP50 0.90 |

All of them are in [FULL-PROJECTS](https://github.com/djenadi1/FULL-PROJECTS). The live apps sleep when nobody uses them, so the first load can take a minute.

### How I use AI tools

I write the code of my projects myself. Two exceptions, stated in each README:

- **SEMCHECK** was built with an AI coding assistant (Claude). The parts it wrote are marked in the code and listed in the README.
- **The data generators** for the snow depth and speed datasets were written with AI help. I planned them, guided the work and debugged them. The models, training and evaluation are my own code.

### Datasets on Hugging Face

<a href="https://huggingface.co/datasets/Ab1231/alpine-snow-depth"><img src="https://img.shields.io/badge/Alpine%20snow%20depth-1%2C556%20images-2f6aa8?style=flat-square&logo=huggingface&logoColor=white" alt="Alpine snow depth dataset" /></a>
<a href="https://huggingface.co/datasets/Ab1231/city-sample-freeway-speed"><img src="https://img.shields.io/badge/Freeway%20speed-150%20cameras-16325c?style=flat-square&logo=huggingface&logoColor=white" alt="Freeway speed dataset" /></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2f6aa8,100:16325c&height=90&section=footer" width="100%" alt="" />
