# Classificador de Similaridade de Imagem

![Language](https://img.shields.io/badge/Language-Python-yellow.svg)
![Framework](https://img.shields.io/badge/Framework-TensorFlow-orange.svg)
![API](https://img.shields.io/badge/API-Keras-red.svg)
![Model](https://img.shields.io/badge/Model-MobileNetV2-blue.svg)
![Environment](https://img.shields.io/badge/Environment-Google%20Colab-lightgrey.svg)

> 📌 Esta é a versão em português do README.  
> You can also read the English version here: [README.md](README.md)

Este projeto é um modelo de deep learning projetado para classificar imagens em categorias predefinidas com base na similaridade visual. Ele utiliza transfer learning (aprendizagem por transferência) com a arquitetura MobileNetV2 para alcançar uma classificação eficiente e precisa, mesmo com um conjunto de dados personalizado relativamente pequeno.

A função principal é receber uma imagem como entrada e classificá-la em uma das categorias treinadas, tais como:
* Relógio
* Cadeira
* Celular
* Lata de Cerveja

Isso serve como o passo fundamental para construir um motor de recomendação visual de produtos mais complexo.

## ✨ Principais Funcionalidades

* **Classificação de Imagens Multi-Classe:** Classifica imagens em uma de quatro categorias distintas de produtos.
* **Transfer Learning:** Utiliza um modelo MobileNetV2 pré-treinado na ImageNet para extrair características visuais poderosas, permitindo um treinamento rápido e de alta performance.
* **Pronto para Dataset Personalizado:** O código é estruturado para treinar com um dataset personalizado organizado em uma estrutura de pastas `train`/`validation`, que pode ser facilmente hospedado no Google Drive.
* **Data Augmentation:** Aplica aumento de dados em tempo real ao conjunto de treinamento para melhorar a generalização do modelo e evitar overfitting.
* **Função de Predição:** Inclui uma função simples e eficaz para classificar novas imagens fornecidas por um caminho local ou URL.

## 🛠️ Tecnologias Utilizadas

* **Framework:** TensorFlow & Keras 
* **Modelo Base:** MobileNetV2 
* **Bibliotecas Principais:** Python 3, NumPy 
* **Manipulação de Dados:** `tf.keras.preprocessing.image.ImageDataGenerator` 
* **Ambiente de Desenvolvimento:** Google Colab (recomendado) 
* **Visualização:** Matplotlib, PIL 

## 📂 Estrutura do Projeto

O projeto assume a seguinte estrutura de dataset, que deve ser colocada no seu Google Drive para uso com o notebook do Colab.

```
Image-Similarity-Classifier/
├── Image_Similarity_Classifier.ipynb  # O notebook principal do Colab
├── dataset/                           # (No seu Google Drive) Pasta raiz do dataset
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
├── README.md                          # Readme em inglês 
└── README.pt-br.md                    # Este arquivo
```

## 🚀 Setup e Instalação

1.  **Clonar o Repositório (Opcional):**
    ```bash
    git clone [https://github.com/your-username/Image-Similarity-Classifier.git](https://github.com/your-username/Image-Similarity-Classifier.git)
    ```

2.  **Preparar o Dataset:**
    -   Crie uma pasta de dataset no seu Google Drive seguindo a estrutura mostrada acima.
    -   Preencha as pastas de `train` com suas imagens para cada classe.
    -   Preencha as pastas de `validation` com um subconjunto menor de imagens para validação (uma divisão de 80/20 entre treino/validação é um bom ponto de partida).

3.  **Abrir no Google Colab:**
    -   Faça o upload do notebook `Image_Similarity_Classifier.ipynb` para o seu ambiente do Google Colab.

4.  **Atualizar o Caminho do Dataset:**
    -   No notebook, encontre a célula sob o **Passo 2** e modifique a variável `BASE_PATH` para apontar para a localização do seu dataset no Google Drive.
    ```python
    # Exemplo:
    BASE_PATH = '/content/drive/MyDrive/my_dataset_folder'
    ```

## ▶️ Como Executar

Siga os passos descritos no notebook `Image_Similarity_Classifier.ipynb`:

1.  **Passo 1: Setup e Dependências:** Execute a primeira célula para importar todas as bibliotecas necessárias.
2.  **Passo 2: Conectar ao Google Drive:** Execute as células para montar seu Drive e definir o caminho correto para o seu dataset. Verifique se as pastas das classes são listadas corretamente.
3.  **Passo 3: Construção do Modelo:** Execute as células para construir a arquitetura do modelo usando o MobileNetV2 como base.
4.  **Passo 4: Preparação e Treinamento dos Dados:** Execute as células para criar os geradores de dados e iniciar o processo de treinamento do modelo.
5.  **Passo 5: Avaliação e Predição:** Use as células finais para testar o modelo treinado com uma nova imagem de uma URL e ver o resultado da classificação.

## 📈 Melhorias Futuras

Este projeto serve como uma base sólida. Aqui estão alguns próximos passos potenciais para evoluí-lo para um sistema de recomendação completo:

* **Fine-Tuning:** Descongele as camadas finais do modelo base MobileNetV2 e continue o treinamento com uma taxa de aprendizado (learning rate) muito baixa para potencialmente melhorar a precisão.
* **Expandir para Busca por Similaridade:**
    * Modifique o modelo para retornar os vetores de características (embeddings) da camada `GlobalAveragePooling2D` em vez da classificação final.
    * Use uma biblioteca como **Annoy** ou **Faiss** para construir um índice de busca rápida a partir dos vetores de características de todos os produtos do seu catálogo.
    * Isso permitirá que você encontre os "N" itens mais visualmente similares a qualquer imagem de entrada, criando um verdadeiro motor de recomendação.
* **Deployment da API:** Faça o deploy do modelo treinado como uma API REST usando **Flask** ou crie uma aplicação web interativa com **Streamlit**, permitindo que os usuários façam upload de imagens e obtenham classificações ou recomendações em tempo real.

## 👨‍💻 Autor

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

## 📜 Licença

Este projeto está sob a Licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.