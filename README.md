# Classification_Model
Cat vs Dog Image Classifier 🐶🐱

An AI image classification project that tells whether an image shows a Dog, a Cat, or Neither. It was built with Google Teachable Machine and runs in the browser with TensorFlow.js.

Live demo: https://majorsandeep11.github.io/Classification_Model/Cat_Dog_Classifier/

About the Project

This project uses machine learning to recognise images. I trained the model on example photos using Google Teachable Machine, exported it in TensorFlow.js format, and built a simple web page that lets anyone upload an image and see the prediction.

Classes
Class	Description
Dog	Photos of dogs (different breeds, poses and backgrounds)
Cat	Photos of cats (different breeds, poses and backgrounds)
Neither	Photos of anything else, such as people, cars, buildings, birds, food and nature

The Neither class stops the model from forcing every image into "Dog" or "Cat". Without it, a photo of a car would still be labelled as one of the two animals.

Technologies Used
Google Teachable Machine (training the model)
TensorFlow.js (running the model in the browser)
HTML and JavaScript (web page)
GitHub and GitHub Pages (hosting)
How It Works
Training: The model learns patterns (shapes, textures, colours) from the example images in each class.
Export: The trained model is exported as model.json, metadata.json and weights.bin.
Prediction: When a user uploads an image, the page loads the model and returns a probability for each class. The class with the highest probability is the result.
Model Details
Model type: Image classification (Teachable Machine, transfer learning)
Number of classes: 3 (Dog, Cat, Neither)
Images per class: ADD NUMBER HERE
Epochs: 50 (default)
Accuracy: ADD YOUR ACCURACY HERE
Project Structure
cat-dog-classifier/
├── index.html
├── README.md
└── model/
    ├── model.json
    ├── metadata.json
    └── weights.bin
How to Run Locally
Download or clone this repository.
Open the folder in VS Code and start the Live Server extension, or run this in the folder:
python -m http.server
Open http://localhost:8000 in your browser.
Upload an image and see the prediction.

Note: Opening index.html by double-clicking will not work, because the browser blocks loading the model files from your computer.


Limitations
Accuracy depends on how many and how varied the training images are.
Blurry images, unusual angles or other animals (such as foxes or wolves) may be misclassified.
The model only knows the 3 classes it was trained on.
Future Improvements
Add more images and more variety to improve accuracy.
Add more animal classes.
Allow live webcam prediction.
Author

Atharva Pandey, Class 10-F School: Army Public School,Bhopal

Acknowledgements
Google Teachable Machine
TensorFlow.js
