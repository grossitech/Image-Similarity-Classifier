# Image Similarity Classifier

![Language](https://img.shields.io/badge/Language-Python-yellow.svg)
![Framework](https://img.shields.io/badge/Framework-TensorFlow-orange.svg)
![API](https://img.shields.io/badge/API-Keras-red.svg)
![Model](https://img.shields.io/badge/Model-MobileNetV2-blue.svg)
![Environment](https://img.shields.io/badge/Environment-Google%20Colab-lightgrey.svg)

> 📌 This is the English version of the README.  
> Você também pode ler a versão em português aqui: [README.pt-br.md](README.pt-br.md)

This project is a deep learning model designed to classify images into predefined categories based on visual similarity. It leverages transfer learning with the MobileNetV2 architecture to achieve efficient and accurate classification, even with a relatively small custom dataset.

The primary function is to take an image as input and classify it into one of the trained categories, such as:
* Watch
* Chair
* Cell Phone
* Beer Can

This serves as the foundational step for building a more complex visual product recommendation engine.

## Key Features

- **Multi-Class Image Classification:** Classifies images into one of four distinct product categories.
- **Transfer Learning:** Uses a pre-trained MobileNetV2 model on ImageNet to extract powerful visual features, allowing for rapid training and high performance.
- **Custom Dataset Ready:** The code is structured to train on a custom dataset organized in a `train`/`validation` folder structure, which can be easily hosted on Google Drive.
- **Data Augmentation:** Applies on-the-fly data augmentation to the training set to improve model generalization and prevent overfitting.
- **Prediction Function:** Includes a simple and effective function to classify new images provided via a local path or URL.

## Technology Stack

- **Framework:** TensorFlow & Keras
- **Base Model:** MobileNetV2
- **Core Libraries:** Python 3, NumPy
- **Data Handling:** `tf.keras.preprocessing.image.ImageDataGenerator`
- **Development Environment:** Google Colab (recommended)
- **Visualization:** Matplotlib, PIL

## Project Structure

The project assumes the following dataset structure, which should be placed in your Google Drive for use with the Colab notebook.

```
Image-Similarity-Classifier/
├── Image_Similarity_Classifier.ipynb  # The main Colab notebook
├── dataset/                           # (On your Google Drive) Root folder for the dataset
│   ├── train/
│   │   ├── watch/
│   │   │   ├── 001.jpg
│   │   │   └── ...
│   │   ├── chair/
│   │   ├── cell_phone/
│   │   └── beer_can/
│   └── validation/
│       ├── watch/
│       ├── chair/
│       ├── cell_phone/
│       └── beer_can/
├── README.pt-br.md                    # Readme in portuguese 
└── README.md                          # This file
```
## Setup and Installation

1.  **Clone the Repository (Optional):**
    ```bash
    git clone [https://github.com/your-username/Image-Similarity-Classifier.git](https://github.com/your-username/Image-Similarity-Classifier.git)
    ```

2.  **Prepare the Dataset:**
    - Create a dataset folder in your Google Drive following the structure shown above.
    - Populate the `train` folders with your images for each class.
    - Populate the `validation` folders with a smaller subset of images for validation (a 80/20 split between train/validation is a good starting point).

3.  **Open in Google Colab:**
    - Upload the `Image_Similarity_Classifier.ipynb` notebook to your Google Colab environment.

4.  **Update Dataset Path:**
    - In the notebook, find the cell under **Step 2** and modify the `BASE_PATH` variable to point to your dataset's location in Google Drive.
    ```python
    # Example:
    BASE_PATH = '/content/drive/MyDrive/my_dataset_folder'
    ```

## How to Run

Follow the steps outlined in the `Image_Similarity_Classifier.ipynb` notebook:

1.  **Step 1: Setup and Dependencies:** Run the first cell to import all necessary libraries.
2.  **Step 2: Connect to Google Drive:** Run the cells to mount your Drive and set the correct path to your dataset. Verify that the class folders are listed correctly.
3.  **Step 3: Model Building:** Execute the cells to build the model architecture using MobileNetV2 as the base.
4.  **Step 4: Data Preparation and Training:** Run the cells to create the data generators and start the model training process.
5.  **Step 5: Evaluation and Prediction:** Use the final cells to test the trained model on a new image from a URL and see the classification result.

## Future Improvements

This project serves as a strong foundation. Here are some potential next steps to evolve it into a full recommendation system:

-   **Fine-Tuning:** Unfreeze the final layers of the MobileNetV2 base model and continue training with a very low learning rate to potentially improve accuracy.
-   **Expand to Similarity Search:**
    - Modify the model to output the feature vectors (embeddings) from the `GlobalAveragePooling2D` layer instead of the final classification.
    - Use a library like **Annoy** or **Faiss** to build a fast-search index from the feature vectors of all products in your catalog.
    - This will allow you to find the "N" most visually similar items to any given input image, creating a true recommendation engine.
-   **API Deployment:** Deploy the trained model as a REST API using **Flask** or create an interactive web application with **Streamlit**, allowing users to upload images and get classifications or recommendations in real-time.

## 👨‍💻 Author

<img 
  align=left 
  margin=10 
  width=80 
  src="https://avatars.githubusercontent.com/u/188269406"
/>
<p>&nbsp&nbsp&nbsp&nbspLuciano Grossi<br/><br/>
    &nbsp&nbsp&nbsp
    <a href="https://github.com/grossitech"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
    <a href="https://twitter.com/lucianogrossi"><img src="https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white" alt="Twitter"></a>
    <a href="https://www.linkedin.com/in/lucianogrossi"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

---

## 📜 License

This project is under the MIT License. See the [LICENSE](LICENSE) file for more details.