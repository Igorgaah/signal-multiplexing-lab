# Multiplexação de Sinais (FDM)

## Descrição

4o laboratório de Telecomunicações II — simulação de multiplexação por divisao de frequência (FDM) de tres sinais modulados (AM-DSB, AM-DSB-SC, entre outros) compartilhando o mesmo canal.

**Categoria:** Estudos (Telecomunicações / Simulação) · **Complexidade:** Média

## Objetivo

Demonstrar computacionalmente o processo de multiplexação por divisao de frequência (FDM), gerando, combinando e analisando espectralmente múltiplos sinais modulados no mesmo meio de transmissão.

## Funcionalidades

- Geração de tres sinais modulados distintos (AM-DSB, AM-DSB-SC, entre outros)
- Multiplexação dos sinais em um único canal composto
- Analise espectral via FFT para verificar a separacao em frequência
- Visualização grafica de cada sinal individual e do sinal multiplexado

## Tecnologias

- **numpy**
- **scipy**
- **matplotlib**

## Estrutura do repositório

```
signal-multiplexing-lab/
├── multiplexacao_fdm_lab4.ipynb
├── requirements.txt
├── LICENSE
├── .gitignore
└── README.md
```

## Como executar

1. Clone este repositório:
   ```bash
   git clone https://github.com/Igorgaah/signal-multiplexing-lab.git
   cd signal-multiplexing-lab
   ```
2. (Opcional, recomendado) Crie um ambiente virtual:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   ```
3. Instale as dependências (veja seção **Instalação**).
4. Abra o notebook com Jupyter ou Google Colab e execute as células em ordem.

## Instalação

```bash
pip install -r requirements.txt
```

## Exemplo de utilização

Execute as células em sequência no Colab/Jupyter. Os parâmetros de amplitude, frequência da portadora e da mensagem de cada sinal podem ser alterados na seção de parâmetros gerais.

## Fluxo do projeto

1. Definição dos parâmetros gerais (fs, duracao, frequências)
2. Geração dos tres sinais de entrada
3. Multiplexação por divisao de frequência
4. Analise espectral do sinal combinado

## Resultados

Gráficos no tempo e na frequência mostrando os tres sinais originais e o sinal multiplexado, evidenciando a separacao espectral entre os canais.

## Melhorias futuras

- Implementar a demultiplexação (filtragem e recuperação de cada canal)
- Adicionar ruido ao canal para avaliar interferência entre canais
- Generalizar para N sinais parametrizaveis

## Autor

**Igor Rafael Marcelo Morais**
GitHub: [@Igorgaah](https://github.com/Igorgaah)
