# 💕 Cute Website - Site Fofo

Um site adorável e interativo para impressionar pessoas especiais! 🌈✨

## 🎁 Características

✨ **20+ GIFs fofos** que mudam aleatoriamente  
🌈 **Gradiente colorido** que muda de cor continuamente  
💕 **Corações pulsando** e dançando  
📬 **Mensagens carinhosas** personalizáveis  
🐱 **Animais dançantes** (emojis que pulam e giram)  
🎆 **Chuva de corações** ao clicar em qualquer lugar  
⭐ **Estrelas piscantes** no fundo  
📱 **100% responsivo** - funciona em celular e desktop  

## 🚀 Como usar

### Opção 1: GitHub Pages (Recomendado)
1. Vá para as configurações do repositório
2. Procure por "Pages" na seção lateral
3. Em "Source" selecione **"main"**
4. Seu site estará disponível em: `https://seu-usuario.github.io/cute-website`

### Opção 2: Abrir localmente
1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/cute-website.git
   ```
2. Abra o arquivo `index.html` no navegador

## 💝 Como personalizar

### Mudar as mensagens
Abra `index.html` e procure pela seção `<section class="messages">`. Edite o texto dentro das tags `<p>`:

```html
<div class="message-card">
    <p>Sua mensagem aqui! 💕</p>
</div>
```

### Adicionar mais GIFs
Abra `script.js` e adicione URLs de GIFs no array `gifsFortos`:

```javascript
const gifsFortos = [
    'https://link-do-seu-gif.gif',
    // adicione mais aqui
];
```

### Mudar as cores
Edite o `style.css`. A cor de fundo está em:

```css
background: linear-gradient(-45deg, #ee7752, #e73c7e, #23a6d5, #23d5ab);
```

## 🌐 Fontes de GIFs

- [Giphy](https://giphy.com)
- [Tenor](https://tenor.com)
- [Imgur](https://imgur.com)

## 📝 Estrutura do Projeto

```
cute-website/
├── index.html      # Página principal
├── style.css       # Estilos e animações
├── script.js       # Funcionalidades JavaScript
└── README.md       # Este arquivo
```

## 💻 Tecnologias Usadas

- HTML5
- CSS3 (com animações)
- JavaScript (vanilla)
- Giphy API (para os GIFs)

## 🎨 Paleta de Cores

- Coral: #ee7752
- Rosa: #e73c7e
- Azul: #23a6d5
- Verde: #23d5ab
- Roxo: #667eea / #764ba2

## 📱 Compatibilidade

- ✅ Chrome/Chromium
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Mobile browsers

## 🤝 Contribuições

Sinta-se livre para fazer fork e enviar pull requests com melhorias!

## 💭 Dicas

- Clique em qualquer lugar da página para ver uma chuva de corações!
- Passe o mouse sobre os animais para vê-los girar
- Clique no botão "Próximo GIF Fofo" para ver novos GIFs aleatórios

## 📄 Licença

Este projeto está sob a licença MIT - veja o arquivo LICENSE para detalhes.

---

**Feito com 💕 para impressionar pessoas especiais!** ✨