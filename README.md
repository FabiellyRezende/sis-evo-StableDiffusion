# Geração de Imagens com Stable Diffusion

## Sobre o projeto

Este projeto foi desenvolvido para a disciplina de Sistemas Evolutivos e Aplicados à Robótica, na Universidade Veiga de Almeida, com o objetivo de explorar o funcionamento do modelo Stable Diffusion na geração de imagens por Inteligência Artificial.

Os experimentos foram realizados utilizando diferentes prompts textuais, analisando aspectos como:

- Tempo de geração das imagens
- Qualidade visual dos resultados
- Fidelidade ao prompt informado
- Limitações do modelo na geração de detalhes

## Modelo utilizado

O experimento foi desenvolvido utilizando o seguinte modelo de difusão:

- Stable Diffusion v1.5 (runwayml/stable-diffusion-v1-5)

## Metodologia

Foram elaborados cinco prompts contendo descrições de personagens, animais e cenários fictícios. Cada prompt foi processado pelo modelo Stable Diffusion, gerando uma imagem correspondente.

Durante cada execução foram registrados:

- Tempo necessário para geração da imagem;
- Qualidade visual do resultado;
- Correspondência entre a imagem gerada e o prompt utilizado.

Os resultados foram organizados em uma tabela comparativa para facilitar a análise do desempenho do modelo.

## Tecnologias utilizadas

- Google Colab
- Python
- PyTorch
- Hugging Face Diffusers
- Transformers
- Stable Diffusion v1.5

## Como executar

1. Abra o notebook no Google Colab ou em ambiente Jupyter.

2. Instale as bibliotecas necessárias:

```bash
pip install diffusers transformers
```

3. Importe as bibliotecas e carregue o modelo Stable Diffusion:

```python
from diffusers import StableDiffusionPipeline
import torch

pipe = StableDiffusionPipeline.from_pretrained(
    "runwayml/stable-diffusion-v1-5",
    torch_dtype=torch.float16
)
pipe = pipe.to("cuda")
```

4. Altere o prompt para gerar diferentes imagens:

```python
prompt = "An astronaut drinking coffee with dinosaurs on Mars"
```

5. Execute o notebook para gerar a imagem automaticamente.

6. A imagem será exibida na tela e salva no arquivo:

```text
output.png
```

## Tabela comparativa

<img width="1004" height="256" alt="image" src="https://github.com/user-attachments/assets/903feb68-d375-4872-937a-62ab21fe8b43" />



## Resultados

Os testes mostraram que o Stable Diffusion foi capaz de gerar imagens de boa qualidade em aproximadamente oito segundos por execução. Em alguns casos, o modelo apresentou pequenas inconsistências visuais, principalmente em detalhes anatômicos ou na interpretação de partes específicas do prompt. Ainda assim, os resultados demonstram a capacidade do modelo em produzir imagens criativas e coerentes a partir de descrições textuais.
