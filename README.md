# Nikola Milović

AI/Machine Learning Engineer · Computer Vision & Edge AI · Montenegro

I build computer-vision systems end to end, from data capture and labeling to deployment on edge devices (NVIDIA Jetson) and in the cloud. I led a computer-vision team and a work package in ENFIELD, a Horizon Europe AI network of excellence, and co-authored research on efficient AI for edge hardware. I have applied this work to industrial inspection, medical imaging and solar energy forecasting.

## Publications

- **Towards Smart and Adaptive Agents for Active Sensing on Edge Devices**: book chapter in *Pervasive Intelligence*, 2026 · [DOI](https://doi.org/10.1201/9788743815211-2) · [arXiv](https://arxiv.org/abs/2501.06262)
- **A Hardware-oriented Approach for Efficient Bayesian Inference Computation and Deployment**: arXiv, 2026 · [arXiv](https://arxiv.org/abs/2607.17855)
- **A Hardware-oriented Approach for Efficient Active Inference Computation and Deployment**: arXiv, 2025 · [arXiv](https://arxiv.org/abs/2508.13177)
- **Deep learning-based classification of colorectal adenomas: A data-driven model for resource efficiency**: *Medical Review*, 2026 · [DOI](https://doi.org/10.2298/MPNS2606067M)
- **EPID: The Enfield PCB Inspection Dataset for Visual Defect Detection**: open dataset, 2025 · [Dataset](https://doi.org/10.5281/zenodo.16811808) · [Description](https://doi.org/10.5281/zenodo.16874934)

## Projects

- [surface-defect-inspection](https://github.com/nikolamilovic1/surface-defect-inspection): segments defects on industrial surfaces, measures each one in millimetres and compares the model with the inspectors' labels (KolektorSDD2; 0.946 average precision, 89% of defects found). U-Net in PyTorch, evaluation as an Amazon SageMaker Processing job, an edge benchmark on an Intel CPU, GPU and NPU (OpenVINO, INT8) and on Qualcomm devices, and the measurement in C++.
- [bone_fracture_image_classification](https://github.com/nikolamilovic1/bone_fracture_image_classification): fracture classification on X-rays with five backbones (CNN, ResNet50, EfficientNet, ViT, DINOv2), PyTorch Lightning, Hydra configs, Grad-CAM and a Gradio demo.
- [rag-docs-assistant](https://github.com/nikolamilovic1/rag-docs-assistant): question answering over PDFs with page citations (RAG). Hybrid search (BM25 and embeddings) in Chroma, Qwen3 4B through Ollama, FastAPI with a web UI, and an evaluation set: 93% correct answers on the EU AI Act.
- [py_nlp_search](https://github.com/nikolamilovic1/py_nlp_search): natural-language product search. A local LLM (Mistral via Ollama) turns shopping queries into validated JSON filters.
- [ecommerce](https://github.com/nikolamilovic1/ecommerce): a React storefront whose search box calls py_nlp_search and shows how each query was understood.
- [meeting-transcriber](https://github.com/nikolamilovic1/meeting-transcriber): a desktop app (Electron) for live meeting transcription with speaker labels, using Soniox real-time speech recognition.
- [Fain-Tech/lowdata-pcb-nas](https://github.com/Fain-Tech/lowdata-pcb-nas): low-data PCB defect detection with neural architecture search, built in the ENFIELD project. My contributions there are under my work account, [@nikolamilovic-ft](https://github.com/nikolamilovic-ft).

## Contact

[LinkedIn](https://www.linkedin.com/in/nikola-milovi%C4%87-285911252/)
