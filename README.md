# Detector Facial e Ocular com OpenCV

## Descrição

Projeto desenvolvido em Python utilizando OpenCV e Haar Cascade para detecção facial e ocular em tempo real através da webcam.

O sistema realiza:

* Captura de vídeo pela webcam
* Conversão da imagem para escala de cinza
* Detecção facial
* Detecção ocular
* Exibição de retângulos ao redor do rosto e olhos

---

# Tecnologias Utilizadas

* Python
* OpenCV
* Haar Cascade
* Webcam

---

# Bibliotecas

```bash
pip install opencv-python
```

---

# Estrutura do Projeto

```text
VISAO_COMPUTACIONAL_OLHOS/
│
├── teste.py
├── README.md
```

---

# Como Executar

Ative o ambiente virtual:

```bash
.venv\Scripts\activate
```

Execute o programa:

```bash
python teste.py
```

---

# Funcionamento

O algoritmo utiliza classificadores Haar Cascade do OpenCV para identificar:

* Rostos
* Olhos

Após a detecção, o sistema desenha retângulos sobre os elementos encontrados na imagem em tempo real.

---

# Conceitos Estudados

* Visão Computacional
* Processamento de Imagens
* OpenCV
* Haar Cascade
* Captura de Webcam
* Escala de Cinza
* Região de Interesse (ROI)

---

# Melhorias Futuras

* Detector de piscadas
* Rastreamento ocular
* Reconhecimento facial
* Detecção de sonolência
* Integração com Dlib
* Integração com MediaPipe

---

# Autor

Tiago Carvalho

```
```
