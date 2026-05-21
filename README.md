# 🧠 My AI Journey: A Comprehensive ML, DL, and Generative AI Portfolio

Welcome to my personal AI & Machine Learning portfolio! This repository tracks my technical progress, projects, and academic exercises across various domains of Artificial Intelligence—ranging from classical Machine Learning and Unsupervised Clustering to Deep Learning sequence modeling, Generative AI (PEFT/LoRA), and stateful Multi-Agent Orchestration.

---

## 📁 Repository Structure

### 🎓 [01. Deep Learning Fundamentals](./01_Deep_Learning_Fundamentals/)
Focuses on the mathematical and practical building blocks of neural networks using PyTorch.
* **`01_pytorch_mnist_digit_classifier.ipynb`**: Feedforward Neural Network (FNN) trained on the MNIST dataset, implementing dropout regularization and evaluation metrics.
* **`02_basic_pytorch_feedforward_nn.ipynb`**: Custom PyTorch neural network building block demonstrating activation functions, autograd backpropagation, and training loops.

### 📊 [02. Classical Machine Learning](./02_Classical_Machine_Learning/)
Hands-on implementations of classical supervised learning algorithms, preprocessing, and model benchmarking.
* **`01_titanic_survival_predictor.ipynb`**: Multi-model classification pipeline using Scikit-Learn (Decision Trees, SVM, Logistic Regression, KNN) on tabular passenger data.
* **`02_supervised_regression_analysis.ipynb`**: Polynomial features and gradient descent regressors for capturing non-linear target relationships.
* **`03_logistic_regression_model.ipynb`**: Standard logistic regression for binary classification and decision boundary plotting.
* **`04_multi_model_classification_comparison.ipynb`**: In-depth precision/recall benchmarking across multiple supervised classifiers.

### 🔬 [03. Unsupervised Learning](./03_Unsupervised_Learning/)
Dimensionality reduction, density clustering, and anomaly detection.
* **`01_pca_dimensionality_reduction_breast_cancer.ipynb`**: Principal Component Analysis (PCA) on medical feature data, visualizing explained variance ratios.
* **`02_dbscan_density_clustering_moons.ipynb`**: DBSCAN density clustering compared against centroid-based clustering (K-Means) for non-linear boundaries and anomaly/outlier detection (labels `-1`).

### 🎬 [04. Natural Language Processing](./04_Natural_Language_Processing/)
Sequence modeling and sentiment classification using recurrent neural networks.
* **`01_imdb_sentiment_analysis_rnn_lstm_gru.ipynb`**: From-scratch text cleaning, custom vocabulary mapping (word-to-index), dynamic batch padding (`pad_sequence`), and comparative benchmarking of RNN, LSTM, and GRU architectures in PyTorch.

### 🎨 [05. Generative AI and PEFT](./05_Generative_AI_and_PEFT/)
State-of-the-art generative modeling, latent spaces, and Parameter-Efficient Fine-Tuning (PEFT).
* **`01_generative_ai_transformers_diffusers_demo.ipynb`**: Hands-on intro to text-gen with GPT-2 and image-gen with Stable Diffusion pipelines.
* **`02_vae_fashion_mnist.ipynb`**: Variational Autoencoder (VAE) using the Reparameterization Trick to generate new visual styles.
* **`03_gan_mnist.ipynb`**: Generative Adversarial Network (GAN) trained to generate realistic digits from random noise.
* **`04_conditional_gan_mnist.ipynb`**: Conditional GAN (CGAN) using class label embeddings to steer the digit generation process.
* **`05_stable_diffusion_image_generation.ipynb`**: Diffusers pipeline experiments with samplers, guidance scale, and prompt editing.
* **`06_lora_stable_diffusion_fine_tuning.ipynb`**: Low-Rank Adaptation (LoRA) for fine-tuning Stable Diffusion's UNet attention layers on target art styles.
* **`07_lora_llm_parameter_efficient_fine_tuning.ipynb`**: LoRA fine-tuning on causal LLMs (GPT-Neo) for specialized financial and tabular generation.

### 🤖 [06. RAG and AI Agents](./06_RAG_and_AI_Agents/)
Production-grade systems building around Large Language Models, Vector Databases, and Multi-Agent Orchestration.
* **`01_gemini_api_function_calling.ipynb`**: Tool registry and function calling pipelines connecting LLMs with external Python tools and APIs via structured JSON parsing.
* **`02_rag_pipeline_context_management.ipynb`**: End-to-end RAG system utilizing SentenceTransformers and FAISS vector databases, introducing sliding-window context memory and optimized chunk sizes.
* **`03_autonomous_ai_agents_planning_loops.ipynb`**: ReAct (Reasoning and Acting) loop architecture built from scratch for multi-step agent reasoning.
* **`04_langchain_lcel_pipelines.ipynb`**: Chain optimization and support ticket triage using LangChain Expression Language (LCEL).
* **`05_langgraph_stateful_agents.ipynb`**: Advanced state-management and hierarchical decision trees using LangGraph for multi-agent support pipelines.

---

## 🛠️ Key Technologies & Frameworks
* **Deep Learning & GenAI**: `PyTorch`, `Hugging Face (Diffusers, Transformers, PEFT)`, `LangChain`, `LangGraph`, `FAISS`.
* **Data Science & ML**: `Scikit-Learn`, `Pandas`, `NumPy`, `Seaborn`, `Matplotlib`, `Yellowbrick`, `SciPy`.

---

*“The journey of a thousand epochs begins with a single forward pass.”* 🚀
