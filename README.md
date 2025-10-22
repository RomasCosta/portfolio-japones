# 🎌 Portfólio Japonês - Flask

Um portfólio elegante e profissional com design inspirado em estética japonesa, utilizando tons pastéis e elementos minimalistas.

## ✨ Características

- **Design Japonês**: Inspirado na estética japonesa com tons pastéis suaves
- **Responsivo**: Funciona perfeitamente em desktop, tablet e mobile
- **Animações Suaves**: Transições e efeitos visuais elegantes
- **Navegação Intuitiva**: Menu fixo com scroll suave entre seções
- **Formulário de Contato**: Sistema de contato funcional
- **Performance Otimizada**: Carregamento rápido e eficiente

## 🎨 Paleta de Cores

- **Bege Suave**: `#E8D5B7` (Cor principal)
- **Bege Claro**: `#F0E6D2` (Cor secundária)
- **Bege Acentuado**: `#D4C4A8` (Cor de destaque)
- **Roxo Suave**: `#6B5B73` (Texto principal)
- **Branco Quente**: `#FAF7F0` (Fundo)

## 🚀 Instalação e Uso

### Pré-requisitos

- Python 3.7 ou superior
- pip (gerenciador de pacotes Python)

### Instalação

1. **Clone ou baixe o projeto**:
   ```bash
   cd portfolio_japones
   ```

2. **Instale as dependências**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Execute a aplicação**:
   ```bash
   python app.py
   ```

4. **Acesse no navegador**:
   ```
   http://localhost:5000
   ```

## 📁 Estrutura do Projeto

```
portfolio_japones/
├── app.py                 # Aplicação Flask principal
├── requirements.txt       # Dependências do projeto
├── README.md             # Este arquivo
├── templates/
│   └── index.html        # Template HTML principal
└── static/
    ├── css/
    │   └── style.css     # Estilos CSS
    ├── js/
    │   └── script.js     # JavaScript interativo
    └── images/           # Imagens (adicione suas fotos aqui)
```

## 🛠️ Personalização

### Informações Pessoais

Edite o arquivo `templates/index.html` para personalizar:

- **Nome e título**: Linha 23-26
- **Descrição pessoal**: Linha 28-31
- **Estatísticas**: Linhas 60-75
- **Informações de contato**: Linhas 300-330

### Projetos

Adicione seus projetos na seção "Projetos" (linhas 200-280):

```html
<div class="project-card">
    <div class="project-image">
        <div class="project-placeholder">
            <i class="fas fa-laptop-code"></i>
        </div>
    </div>
    <div class="project-content">
        <h3 class="project-title">Seu Projeto</h3>
        <p class="project-description">Descrição do projeto...</p>
        <div class="project-tech">
            <span class="tech-tag">React</span>
            <span class="tech-tag">Node.js</span>
        </div>
        <div class="project-links">
            <a href="#" class="project-link">Demo</a>
            <a href="#" class="project-link">Código</a>
        </div>
    </div>
</div>
```

### Habilidades

Modifique as habilidades na seção "Skills" (linhas 140-190):

```html
<div class="skill-item">
    <i class="fab fa-python"></i>
    <span>Sua Habilidade</span>
</div>
```

### Foto de Perfil

1. Adicione sua foto na pasta `static/images/`
2. Substitua o placeholder na linha 80:

```html
<div class="about-image">
    <img src="{{ url_for('static', filename='images/sua-foto.jpg') }}" 
         alt="Sua Foto" class="profile-image">
</div>
```

## 🎯 Funcionalidades

### Navegação
- Menu fixo com scroll suave
- Menu mobile responsivo
- Destaque automático da seção ativa

### Animações
- Efeito de digitação no título principal
- Cards flutuantes com animação
- Contadores animados nas estatísticas
- Transições suaves entre seções

### Interatividade
- Efeitos hover em todos os elementos
- Formulário de contato funcional
- Cursor personalizado
- Partículas flutuantes de fundo

## 📱 Responsividade

O portfólio é totalmente responsivo e se adapta a:

- **Desktop**: Layout completo com grid
- **Tablet**: Layout adaptado com colunas empilhadas
- **Mobile**: Layout otimizado para telas pequenas

## 🎨 Fontes Utilizadas

- **Inter**: Fonte principal (limpa e moderna)
- **Noto Sans JP**: Fonte japonesa para elementos especiais

## 🔧 Tecnologias Utilizadas

- **Backend**: Flask (Python)
- **Frontend**: HTML5, CSS3, JavaScript ES6+
- **Ícones**: Font Awesome 6.0
- **Fontes**: Google Fonts (Inter + Noto Sans JP)

## 📄 Licença

Este projeto é de uso livre para fins pessoais e profissionais.

## 🤝 Contribuições

Sinta-se à vontade para contribuir com melhorias:

1. Fork o projeto
2. Crie uma branch para sua feature
3. Commit suas mudanças
4. Push para a branch
5. Abra um Pull Request

## 📞 Suporte

Se tiver dúvidas ou precisar de ajuda, entre em contato através do formulário no portfólio ou abra uma issue no repositório.

---

**Desenvolvido com ❤️ e inspiração na estética japonesa** 🎌
