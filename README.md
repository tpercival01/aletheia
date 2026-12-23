# Aletheia

Link to PDF of paper: https://drive.google.com/file/d/1qXs36toaecWxzx7S2OBXLHUG5voLVPHB/view?usp=sharing

## Introduction

As Generative AI (GAI) becomes increasingly sophisticated, distinguishing between human and synthetic text has become a critical challenge for digital literacy. Aletheia is a privacy-preserving Chrome Extension and educational framework designed to detect AI-generated text in real-time.

Unlike traditional detectors that require data to be sent to a remote server, Aletheia runs entirely within the browser. It utilizes a quantized DistilBERT model executed via WebAssembly (WASM) to perform local text inference without requiring a remote inference API.

## Features

- Client-Side Inference: Powered by Transformers.js and ONNX Runtime, with local model inference. Model assets may require downloading; local inference alone is not a comprehensive privacy guarantee.

- Real-Time DOM Analysis: Utilizes an optimized MutationObserver to scan dynamic content (e.g., Reddit, Twitter/X) with performance dependent on page content and device capabilities.

- Explainable AI (XAI): Provides granular confidence scores via interactive tooltips, moving beyond binary "True/False" flags to help users understand probabilistic uncertainty.

- Educational Ecosystem: Integrated with a companion pedagogical platform hosted on GitHub Pages, featuring interactive quizzes and modules to improve the user's AI-generated text detection skills.

- Optimized Performance: Uses 8-bit quantised models; inference latency depends on hardware and workload.

## Technology Stack

- Model: Fine-tuned distilbert-base-uncased (Quantized to INT8).

- Frontend: Chrome Manifest V3, JavaScript (ES6+), HTML/CSS.

- Inference Engine: @huggingface/transformers (WASM).

- Training: PyTorch, Hugging Face optimum for ONNX conversion.

![Image title](aletheia.gif)

## Installation
TO RUN ALETHEIA, YOU WILL NEED TO SET YOUR CHROME EXTENSIONS TO DEVELOPER MODE

1. Open Chrome Extensions management page.
2. Turn on "Developer Mode".
3. Clone this repo into a safe location.
4. Open the root folder and run the commands: "npm install" then "npm run build".
5. Once done, you should see a "Build" folder.
6. Now go back to chrome, click "Load unpacked" and select that build folder.

## Research limitations

AI-generated text detection is probabilistic and can produce false positives and false negatives. Scores are not proof of authorship and should not be used as the sole basis for consequential decisions.

## Contributing

This repository primarily serves as the codebase for an MSc dissertation project. While formal contributions are not expected, feedback or suggestions are welcome.

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
