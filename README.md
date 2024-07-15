# Landscape Image Colorization using U-Net

This project implements a Deep Learning model to automatically colorize grayscale landscape images. It utilizes a U-Net inspired Encoder-Decoder architecture built with TensorFlow and Keras to map grayscale input to RGB output.

## Project Overview
- **Objective:** Reconstruct color information from single-channel grayscale images.
- **Model Architecture:** U-Net (Encoder-Decoder with skip connections).
- **Dataset:** Landscape images (Grayscale and Color pairs).
- **Frameworks:** TensorFlow, Keras, OpenCV.

## Model Details
The architecture consists of:
1. **Encoder:** Successive Convolutional layers to extract features and reduce spatial dimensions.
2. **Decoder:** Transposed Convolutional layers to upsample features back to the original image size.
3. **Skip Connections:** Concatenating encoder features with decoder features to preserve fine-grained spatial details.

## Getting Started

### Prerequisites
Ensure you have Python 3.8+ installed. You will also need a GPU for efficient training, though inference can run on a CPU.

### Installation
1. Clone this repository:
   ```bash
   git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
   cd your-repo-name