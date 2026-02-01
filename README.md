# 🎮 Cards de Personagens – CSS Organizado

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge)

Este é um projeto educacional criado para praticar e consolidar conceitos fundamentais de organização de CSS, com foco no uso de Variáveis CSS e da metodologia BEM (Block, Element, Modifier). A proposta é aprender CSS de forma visual, prática e organizada, simulando uma interface simples de seleção de personagens, semelhante a telas iniciais de jogos.

---

## 🎯 Objetivo do Projeto

O objetivo deste projeto pessoal é praticar o uso de variáveis CSS para padronização visual, aplicar corretamente a metodologia BEM na organização das classes, criar componentes reutilizáveis, trabalhar variações visuais sem duplicação de código e desenvolver uma interface visual atrativa usando apenas HTML e CSS.

---

## 🧠 Conceitos Utilizados

### 🎨 Variáveis CSS

As variáveis CSS são definidas no seletor :root e reutilizadas em todo o projeto para manter consistência visual e facilitar manutenção e personalização futura.

Exemplo de definição:

```css
:root {
  --fire-color: #e63946;
  --water-color: #457b9d;
  --earth-color: #2a9d8f;
  --radius: 12px;
  --padding: 16px;
}
```

Exemplo de uso:

```css
.character {
  padding: var(--padding);
  border-radius: var(--radius);
}
```

.character--fire {
  border: 3px solid var(--fire-color);
}

---

### 🧱 Metodologia BEM (Block, Element, Modifier)

A metodologia BEM é usada para organizar as classes CSS de forma clara, previsível e escalável.

Block representa o componente principal.  
Element representa uma parte interna do bloco.  
Modifier representa uma variação visual ou de estado.

Exemplo de estrutura HTML utilizando BEM:

```html
<div class="character character--fire">
  <h2 class="character__name">Pyron</h2>
  <p class="character__description">Mestre do fogo e das explosões.</p>
  <button class="character__button">Selecionar</button>
</div>
```

---

## 🧩 Estrutura do Projeto

```text
├── index.html
└── style.css
```

O arquivo index.html contém a estrutura da interface e a aplicação das classes BEM.  
O arquivo style.css concentra as variáveis CSS, estilos base, blocos, elementos e modifiers.

---

## 🖼️ Descrição da Interface

A interface apresenta uma tela de seleção de personagens, onde cada card representa um personagem com um tipo de poder. Os poderes são representados visualmente por modifiers BEM, que alteram cores, bordas e estilos do botão. Todos os estilos são controlados por variáveis CSS, facilitando ajustes globais. Há feedback visual ao passar o mouse sobre os cards, tornando a experiência mais interativa.

---

## 🎮 Personagens

Pyron — Poder: Fogo — Modifier: .character--fire  
Aqualis — Poder: Água — Modifier: .character--water  
Terron — Poder: Terra — Modifier: .character--earth  

---

## 🚀 Como Executar o Projeto

1. Faça o download ou clone este repositório  
2. Abra o arquivo index.html em qualquer navegador moderno  
3. Interaja com os cards para observar os efeitos visuais  

Não é necessário instalar dependências, bibliotecas externas ou servidor local.

---

## 🧪 Possíveis Evoluções

Adicionar novos personagens e modifiers.  
Criar estados ativos com JavaScript.  
Implementar animações mais avançadas.  
Adaptar a interface para uma tela completa de jogo.

---

## ✅ Licença

- **Permissão de Uso:** O código pode ser usado somente para fins educacionais.
- **Modificação e Distribuição:** Qualquer pessoa pode modificar o código e redistribuí-lo, seja na forma original ou modificada, desde que citando autores.
- **Inclusão da Licença:** Ao redistribuir o software, a licença original e o aviso de direitos autorais devem ser incluídos no código fonte ou na documentação, garantindo que futuros usuários conheçam seus direitos.
- **Isenção de Garantia:** O software é fornecido "como está", sem garantias de qualquer tipo, explícitas ou implícitas. Os autores não são responsáveis por quaisquer danos decorrentes do uso do software.

---

## 👩🏻‍💻 Autora

- [@alinetakai](https://github.com/alinetakai)
