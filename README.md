# Experimentos de Deep Learning com TensorFlow Playground

Este roteiro apresenta quatro experimentos para uma aula introdutória sobre redes neurais. A ferramenta funciona diretamente no navegador: [TensorFlow Playground](https://playground.tensorflow.org/).

**Objetivo:** observar como uma rede neural aprende padrões, como a arquitetura afeta a classificação e como a taxa de aprendizado influencia o treinamento.

> **Antes de começar:** selecione **Classification** em *Problem type*. Em *Features*, mantenha apenas `X₁` e `X₂` ativos. Use **Reset** antes de cada nova execução. Os resultados podem variar conforme a inicialização aleatória. Registre também as configurações e os valores de *Training loss* e *Test loss* em cada captura.

## Experimento 1: Como uma rede neural aprende?

**Objetivo:** visualizar o ajuste da fronteira de decisão durante o treinamento.

### Configuração

| Parâmetro | Valor |
|---|---|
| Problem type | Classification |
| Dataset | Circle |
| Activation | Tanh |
| Learning rate | 0.03 |
| Hidden layers | 1 |
| Neurons | 4 |
| Features | X₁ e X₂ |
| Noise | 0 |

### Procedimento

1. Ajuste os parâmetros conforme a tabela.
2. Observe a distribuição inicial das duas classes.
3. Clique em **Play** para iniciar o treinamento.
4. Observe a mudança das regiões coloridas no painel **Output** e a evolução de *Training loss*.
5. Pause quando a fronteira de decisão estiver visivelmente estabilizada.

### O que observar

- A rede ajusta seus pesos com base nos exemplos de treinamento.
- As regiões de decisão mudam ao longo das épocas.
- O erro de treinamento tende a diminuir, embora possa oscilar.

**Pergunta para discussão:** como a rede aprendeu a separar as classes sem receber uma regra geométrica explícita?

### Figura 1: Aprendizado da rede neural

![Experimento 1 - treinamento com dataset Circle](imagens/experimento-1.png)

*Substitua o caminho acima pelo nome do seu print. Sugestão: capture a arquitetura, a saída e o erro após o treinamento.*

---

## Experimento 2: Qual é o efeito das camadas ocultas?

**Objetivo:** comparar a capacidade de representação de arquiteturas diferentes.

### Configuração comum

| Parâmetro | Valor |
|---|---|
| Problem type | Classification |
| Dataset | Circle |
| Activation | Tanh |
| Learning rate | 0.03 |
| Features | X₁ e X₂ |
| Noise | 0 |

### Procedimento

1. Configure **1 camada oculta com 2 neurônios** e clique em **Play**.
2. Observe a fronteira de decisão e anote o erro após um número definido de épocas (por exemplo, 1.000).
3. Clique em **Reset**.
4. Configure **2 camadas ocultas com 4 neurônios em cada uma**.
5. Execute até o mesmo número de épocas e compare a saída e os erros.

### O que observar

- Arquiteturas com mais neurônios e camadas podem representar fronteiras mais complexas.
- Uma arquitetura maior não garante menor erro em toda execução.
- Nesta comparação, **a profundidade e a largura mudam simultaneamente**; portanto, o experimento ilustra a mudança de arquitetura, mas não isola o efeito da profundidade.

**Pergunta para discussão:** aumentar o número de camadas sempre melhora a classificação? Por quê?

### Figura 2: Comparação de arquiteturas

![Experimento 2 - comparação entre arquiteturas](imagens/experimento-2.png)

*Insira um print comparativo das duas configurações, ou monte uma imagem com as duas capturas lado a lado.*

---

## Experimento 3: Como a taxa de aprendizado influencia o treinamento?

**Objetivo:** observar como o tamanho dos passos de atualização dos pesos afeta a convergência.

### Configuração comum

| Parâmetro | Valor |
|---|---|
| Problem type | Classification |
| Dataset | Circle |
| Activation | Tanh |
| Hidden layers | 1 |
| Neurons | 4 |
| Features | X₁ e X₂ |
| Noise | 0 |

### Procedimento

1. Configure **Learning rate = 0.001** e inicie o treinamento.
2. Anote o erro após um número fixo de épocas (por exemplo, 1.000).
3. Reinicie e repita com **Learning rate = 0.03**.
4. Reinicie e repita com **Learning rate = 1**.
5. Compare a evolução do erro e a estabilidade das regiões de decisão.

### O que observar

| Taxa | Comportamento esperado |
|---|---|
| 0.001 | Ajustes menores e, em geral, treinamento mais lento |
| 0.03 | Possível convergência mais rápida |
| 1 | Risco maior de oscilações ou instabilidade |

**Atenção:** os resultados não são garantidos; dependem também dos pesos iniciais e dos demais parâmetros.

**Pergunta para discussão:** por que uma taxa de aprendizado muito alta pode dificultar o treinamento?

### Figura 3: Comparação das taxas de aprendizado

![Experimento 3 - comparação de learning rates](imagens/experimento-3.png)

*Insira uma montagem com os resultados das três taxas, preferencialmente com o mesmo número de épocas.*

---

## Experimento 4: Classificação de padrões complexos

**Objetivo:** investigar a dificuldade de aprender fronteiras de decisão não lineares usando o conjunto de dados *Spiral*.

### Configuração comum

| Parâmetro | Valor |
|---|---|
| Problem type | Classification |
| Dataset | Spiral |
| Activation | Tanh |
| Learning rate | 0.03 |
| Features | X₁ e X₂ |
| Noise | 0 |

### Procedimento

1. Configure **1 camada oculta com 2 neurônios** e treine.
2. Anote os erros e observe a separação entre as espirais.
3. Reinicie e configure **2 camadas com 4 neurônios cada**.
4. Repita com **3 camadas com 8 neurônios cada**.
5. Compare os resultados após o mesmo número de épocas. Se necessário, continue o treinamento e observe a diferença.

### O que observar

- O conjunto *Spiral* exige uma fronteira de decisão mais complexa.
- Redes com maior capacidade podem representar padrões que redes menores têm dificuldade de aprender.
- Mais capacidade não garante convergência rápida ou generalização superior.

**Pergunta para discussão:** qual é a relação entre a complexidade dos dados e a arquitetura da rede neural?

### Figura 4: Classificação do conjunto Spiral

![Experimento 4 - classificação de espirais](imagens/experimento-4.png)

*Insira uma montagem com as três arquiteturas e seus respectivos resultados.*

---

## Síntese para a aula

1. **Aprendizado:** os pesos são ajustados durante o treinamento para reduzir uma função de perda.
2. **Arquitetura:** camadas e neurônios influenciam a capacidade de representar padrões.
3. **Taxa de aprendizado:** controla a magnitude das atualizações dos pesos.
4. **Complexidade dos dados:** padrões mais difíceis podem exigir arquiteturas e configurações mais adequadas.

**Questão final para os estudantes:** se uma rede apresenta alto erro de treinamento, quais mudanças poderíamos testar e como avaliaríamos se elas realmente ajudaram?

## Referência

- [TensorFlow Playground: A Neural Network Playground](https://playground.tensorflow.org/)
