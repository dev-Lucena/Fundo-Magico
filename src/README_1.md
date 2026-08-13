# 🎨 Fundo Mágico

Transforme suas ideias em backgrounds incríveis com o poder da IA. Descreva o que você imagina e veja a magia acontecer.

Projeto desenvolvido durante a imersão **"Semana do Zero ao Programador Contratado"** (DevEmDobro).

## 📖 Sobre o projeto

O **Fundo Mágico** é um site onde o usuário descreve, em texto livre, o background que deseja (ex: *"azul claro para azul marinho"* ou *"céu estrelado à noite"*). Essa descrição é enviada para um workflow de automação no **n8n**, que utiliza a **API do Google Gemini** para gerar código HTML/CSS correspondente. O resultado é aplicado dinamicamente como plano de fundo da página, e o código gerado também é exibido na tela para o usuário visualizar.

## ✨ Funcionalidades

- Formulário para descrever o background desejado
- Integração com IA (Google Gemini) via workflow no n8n
- Aplicação dinâmica do CSS gerado como background da página
- Exibição do código HTML e CSS gerados
- Indicador de carregamento durante a geração

## 🛠️ Tecnologias utilizadas

- **HTML5**
- **CSS3**
- **JavaScript** (puro, sem frameworks)
- **n8n** (automação/orquestração do fluxo com a IA)
- **Google Gemini API** (geração do código HTML/CSS)

## 🚀 Como funciona

1. O usuário descreve o background desejado no formulário
2. O JavaScript envia essa descrição via `POST` para um Webhook do n8n
3. O workflow no n8n encaminha a descrição para o Google Gemini, que gera um JSON com `code` (HTML) e `style` (CSS)
4. O n8n processa e limpa essa resposta, devolvendo o JSON para o site
5. O JavaScript injeta o CSS retornado na página, aplicando o novo background, e exibe o código gerado

## ▶️ Como rodar localmente

Basta abrir o arquivo `index.html` no navegador. Não é necessário nenhum processo de build.

> ⚠️ **Observação:** a geração de backgrounds depende do workflow estar ativo no n8n. Caso o link do webhook esteja expirado ou o trial tenha encerrado, a funcionalidade de geração via IA não estará disponível — o restante do site continua funcionando normalmente.

## 📂 Estrutura do projeto

```
Fundo Mágico/
├── index.html
└── src/
    ├── css/
    │   ├── reset.css
    │   ├── estilos.css
    │   └── responsivo.css
    └── js/
        └── index.js
```

## 👤 Autor

Desenvolvido por **Victor Lucena**, durante a jornada de estudos rumo a desenvolvedor fullstack web.

---

*Projeto criado para fins de aprendizado, durante a imersão "Semana do Zero ao Programador Contratado".*
