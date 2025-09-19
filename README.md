# 🍺 EscolhaCervejaPro

**Fluxo inteligente para ajudar o usuário a escolher o tipo de cerveja ideal, criado com Microsoft Copilot Studio.**

---

## 📘 Visão Geral

Este projeto utiliza o Microsoft Copilot Studio para criar um agente conversacional que recomenda estilos de cerveja com base nas preferências do usuário. O fluxo é totalmente em português e foi pensado para ser intuitivo, mesmo para quem não tem experiência técnica.

---

## 🚀 Como Criar o Agente no Copilot Studio

### 🧭 Etapa 1: Acessar o Copilot Studio

1. Abra o navegador (Chrome, Edge ou Firefox).
2. Acesse: [https://copilotstudio.microsoft.com](https://copilotstudio.microsoft.com)
3. Faça login com sua conta Microsoft.

---

### 🛠️ Etapa 2: Criar um novo Agente (Copiloto)

> ⚠️ “Copiloto” é o nome usado para o agente conversacional. Criar um Copiloto = Criar um Agente.

1. Clique em **“Criar Copiloto”**.
2. Nomeie como `EscolhaCervejaPro`.
3. Descrição: `Fluxo inteligente para ajudar o usuário a escolher o tipo de cerveja ideal`.
4. Idioma: `pt-BR`.
5. Clique em **“Criar”**.

---

### 🧪 Etapa 3: Criar Variáveis Globais

No menu lateral, clique em **“Variáveis”** e crie as seguintes variáveis com escopo **Global**:

| Nome               | Tipo   | Descrição                              |
|--------------------|--------|----------------------------------------|
| userBitterness     | Texto  | Nível de amargor preferido             |
| userABV            | Texto  | Teor alcoólico desejado                |
| userRetrogosto     | Texto  | Perfil de sabor                        |
| userDrinkability   | Texto  | Facilidade de beber                    |
| userOccasion       | Texto  | Ocasião de consumo                     |
| userFoodPairing    | Texto  | Tipo de comida para harmonização       |
| userPreferredStyle | Texto  | Estilo preferido (opcional)            |
| beerScores         | Objeto | Dicionário de pontuação dos estilos    |

---

### 🧩 Etapa 4: Criar o Tópico “EscolherCerveja”

1. Vá para **“Tópicos”** > **“Novo tópico”**.
2. Nomeie como `EscolherCerveja`.
3. Marque como **Global**.
4. Adicione frases de ativação:
   - “Quero escolher uma cerveja”
   - “Me recomende uma cerveja”
   - “Sugira uma cerveja”
   - “Qual cerveja tomar”
   - “Escolher cerveja”

---

### 🧱 Etapa 5: Criar as Perguntas de Preferência

Adicione blocos de **Pergunta ao usuário** com tipo **Escolha** para cada item:

- Amargor → `userBitterness`
- Teor alcoólico → `userABV`
- Retrogosto → `userRetrogosto`
- Drinkability → `userDrinkability`
- Ocasião → `userOccasion`
- Harmonização → `userFoodPairing`

Cada opção deve salvar o valor correspondente na variável indicada.

---

### ⚙️ Etapa 6: Criar Ação de Pontuação

1. Adicione um bloco de **Ação personalizada**.
2. Cole o código de pontuação que atribui valores aos estilos de cerveja com base nas respostas do usuário.
3. Ordene o dicionário `beerScores` por pontuação decrescente.

---

### 📢 Etapa 7: Exibir Recomendação

Adicione um bloco de **Mensagem ao usuário** com o seguinte conteúdo:

```markdown
Aqui estão os estilos de cerveja mais compatíveis com o que você respondeu:

{% for beer, score in beerScores.items() if score > 0 %}
- **{{beer}}** (Pontuação: {{score}})
{% endfor %}

Gostaria que eu detalhasse o perfil de sabor da cerveja mais recomendada?

