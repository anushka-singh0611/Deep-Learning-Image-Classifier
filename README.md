# Deep Learning Image Classifier

A Deep Learning based **Image Classification Web Application** built using Python, TensorFlow, Keras, and Flask.

The application allows users to upload an image and uses a pretrained **VGG19** deep learning model to predict the object present in the image.

## Project Overview

This project demonstrates how a pretrained Deep Learning model can be integrated into a web application.

The user uploads an image through the Flask web interface. The image is then:

1. Uploaded to the application
2. Resized to `224x224`
3. Preprocessed using TensorFlow/Keras
4. Passed to the VGG19 model
5. Classified using ImageNet classes
6. Displayed as the prediction

## Technologies Used

* Python
* TensorFlow
* Keras
* VGG19
* Flask
* NumPy
* ImageNet

## Project Structure

```text
Deep-Learning-Image-Classifier/
│
├── images/
├── static/
├── templates/
├── uploads/
├── app.py
├── Untitled.ipynb
├── vgg19.h5
└── README.md
```

## How It Works

```text
User Uploads Image
        ↓
Flask Web Application
        ↓
Image Preprocessing
        ↓
VGG19 Deep Learning Model
        ↓
ImageNet Classification
        ↓
Predicted Class
```

## Installation

Clone the repository:

```bash
git clone https://github.com/krishnaik06/DL-Project-For-Beginner.git
cd DL-Project-For-Beginner
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install the required dependencies:

```bash
pip install tensorflow flask numpy gevent
```

## Run the Application

Start the Flask application:

```bash
python app.py
```

Then open the local Flask URL shown in your terminal and upload an image.

## Model

The project uses the **VGG19** architecture with ImageNet classification.

The application loads the trained model from:

```text
vgg19.h5
```

The uploaded image is resized to `224x224` before being passed to the model.

## Example

Upload an image such as a:

* Dog
* Cat
* Car
* Bird
* Food item
* Other ImageNet-supported object

The model returns its predicted class.

## Learning Objectives

This project is useful for beginners who want to learn:

* Deep Learning
* Image Classification
* Transfer Learning
* VGG19
* TensorFlow/Keras
* Flask
* Model Deployment
* Integrating Machine Learning models with web applications

## Future Improvements

* Add a modern frontend
* Display prediction confidence
* Add multiple model options
* Improve error handling
* Deploy the application online
* Add drag-and-drop image upload

## Original Repository

This project is based on the original repository by Krish Naik:

https://github.com/krishnaik06/DL-Project-For-Beginner
