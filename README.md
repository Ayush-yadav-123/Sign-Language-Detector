# Sign-Language-Detector
This project is a Real-time American Sign Language (ASL) Alphabet Detector that leverages Deep Learning (CNN) to recognize hand gestures. The primary goal is to build communication tools for the deaf and hard-of-hearing community.
# Data Preprocessing Pipeline
To ensure the model performs accurately, the following preprocessing steps were applied to the raw dataset:
Normalization: Pixel values were scaled from the range [0, 255] to [0, 1] to speed up convergence during training.
Reshaping: The flat 1D pixel arrays were converted back into a 4D tensor shape of (-1, 28, 28, 1) to be compatible with the Convolutional layers.Label
Encoding: Categorical labels were handled to map specifically to the 25 classes present in the Sign-Language MNIST dataset.2. 
# CNN Model Architecture 
The model is built using a Sequential API with a focus on spatial feature extraction:
*Feature Extraction: Two Conv2D layers (32 and 64 filters) use 3 \times 3 kernels to identify edges, corners, and textures of hand signs.
*Dimensionality Reduction: MaxPooling2D layers reduce the spatial size of the representation by half at each step (26 \times 26 \rightarrow 13 \times 13$ and $11 \times 11 \rightarrow 5 \times 5$).
*Classification Head: A Flatten layer converts the 2D features into a 1600-element vector, followed by a Dense layer with 128 neurons for high-level reasoning.
*Final Prediction: The last Dense layer with 25 units uses Softmax activation to provide probability scores for each alphabet class.
# Training Insights
*Optimizer: The Adam optimizer was used for efficient gradient descent.
*Loss Function: sparse_categorical_crossentropy was chosen to handle integer-encoded labels.
*Efficiency: Each training epoch took approximately 10–14 seconds, demonstrating an optimized training loop.
*Final Performance: The model achieved a Test Accuracy of 94.48% on unseen data, proving its ability to generalize.
# Real-Time Inference Speed
The model is highly optimized for production:
*Inference Latency: Real-time predictions average between 32ms to 52ms per frame, allowing for a smooth 20+ FPS experience on standard hardware.
*Deployment Format: The final model is saved in the modern .keras format for easy integration into different environments.
# Challenges & Future Scope
*Current Limitation: Real-world performance can be affected by complex backgrounds and poor lighting conditions.
*Future Enhancement: Plan to implement Data Augmentation (rotation, zoom, and shifts) to make the model more robust against camera noise.
*Extension: Integrate a text-to-speech module to "speak" the recognized letters out loud.
