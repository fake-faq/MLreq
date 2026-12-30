# Решения заданий 1–5 (Вариант 2) для Google Colab

Все ноутбуки подготовлены для запуска в **Google Colab**.

| Задание | Тема | Вариант 2 (датасет) | Ноутбук | Colab |
| --- | --- | --- | --- | --- |
| 1 | KNN (классификация) | `breast-cancer.csv` | `Task1_KNN_breast_cancer.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fake-faq/MLreq/blob/main/solutions/Task1_KNN_breast_cancer.ipynb) |
| 2 | Линейная нейронная сеть | `breast-cancer.csv` | `Task2_LinearNN_breast_cancer.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fake-faq/MLreq/blob/main/solutions/Task2_LinearNN_breast_cancer.ipynb) |
| 3 | CNN (свёрточная нейросеть) | `Породы собак.zip` | `Task3_CNN_dog_breeds.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fake-faq/MLreq/blob/main/solutions/Task3_CNN_dog_breeds.ipynb) |
| 4 | Transfer Learning (MobileNetV2 + DenseNet121) | `Pediatric chest X-rays.zip` | `Task4_TransferLearning_xray.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fake-faq/MLreq/blob/main/solutions/Task4_TransferLearning_xray.ipynb) |
| 5 | RNN / BiLSTM (анализ тональности) | `sentiment_data.csv` | `Task5_RNN_sentiment_data.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fake-faq/MLreq/blob/main/solutions/Task5_RNN_sentiment_data.ipynb) |

## Примечания по запуску в Colab
- **Задания 1, 2 и 5:** CSV-файлы автоматически подгружаются напрямую из этого репозитория (`raw.githubusercontent.com/fake-faq/MLreq/main/...`). Если доступа нет — сработает ручная загрузка `files.upload()`.
- **Задания 3 и 4:** Архивов с изображениями нет в репозитории. По умолчанию ноутбук ищет архив на Google Drive (`/content/drive/MyDrive/<имя архива>.zip`); если его там нет — откроется окно `files.upload()`.
- **GPU:** Для заданий **3, 4 и 5** рекомендуется включить ускоритель **T4 GPU** (*Среда выполнения → Сменить среду выполнения → T4 GPU*).
