# Pacote Web Oficial — GPGOV
**Grupo de Pesquisa em Gestão, Políticas Públicas e Governança no Setor Público**

Este pacote contém toda a estrutura visual, código-fonte inicial e arquivos gráficos necessários para publicar o site oficial do **GPGOV** seguindo fielmente a identidade visual aprovada.

---

## 1. Estrutura de Arquivos do Pacote

```text
pacote_site_gpgov/
├── index.html                          # Estrutura completa da página inicial (responsiva e pronta para editar)
├── README.md                           # Este guia de implementação e design tokens
├── css/
│   └── gpgov-theme.css                 # Folha de estilos completa com variáveis CSS, tipografia e componentes
└── assets/
    ├── logo-gpgov-oficial.png          # Logotipo oficial completo (Azul Celeste Claro #6BA4C8 + Ouro #C59B27)
    ├── croqui-arquitetonico-gpgov.png  # Desenho isolado do prédio (torre, marquise, rampa e espelho d'água)
    ├── logo-gpgov-tipografico.svg      # Logotipo vetorial apenas tipográfico (ideal para cabeçalhos leves)
    └── favicon-gpgov.svg               # Ícone vetorial para aba do navegador (favicon)
```

---

## 2. Design Tokens (Cores & Tipografia)

### Paleta de Cores Oficial
| Papel | Nome | Código HEX | Variável CSS | Uso Recomendado |
| :--- | :--- | :--- | :--- | :--- |
| **Primária** | Azul Celeste Claro | `#6BA4C8` | `--gpgov-primary` | Logotipo, botões principais, destaques e links ativos |
| **Primária Hover** | Azul Cerúleo | `#4B799E` | `--gpgov-primary-dark` | Hover de botões, tags e subtítulos técnicos |
| **Secundária** | Ouro Modernista | `#C59B27` | `--gpgov-secondary` | Filetes divisores, detalhes arquitetônicos e acentos |
| **Fundo** | Branco Papel | `#FBFBFA` | `--gpgov-bg` | Fundo principal do site (conforto visual para leitura) |
| **Texto Principal** | Azul Petróleo Profundo | `#1B4353` | `--gpgov-ink` | Títulos, corpo de texto e rodapé institucional |
| **Apoio 1** | Ocre Terracota | `#B85B28` | `--gpgov-accent-terracotta` | Categorias de publicações e gráficos |
| **Apoio 2** | Cinza Concreto | `#8E9AA6` | `--gpgov-accent-concrete` | Bordas sutis, metadados e gráficos |
| **Apoio 3** | Verde Governança | `#3A5A40` | `--gpgov-accent-sage` | Eixos de sustentabilidade e indicadores |

### Tipografia (Google Fonts — já importada no CSS)
* **Títulos (`--font-heading`):** `DM Sans` (Pesos 500 e 700)
* **Corpo de Texto (`--font-body`):** `Plus Jakarta Sans` (Pesos 400, 500 e 600)
* **Dados / Metadados (`--font-accent`):** `Space Grotesk` (Pesos 500 e 600)

---

## 3. Como Colocar o Site no Ar

1. **Edição de Conteúdo:** Abra o arquivo `index.html` em qualquer editor (como VS Code) e substitua os textos de exemplo das seções **Linhas de Pesquisa**, **Publicações** e **Coordenação e Pesquisadores** pelos dados reais do grupo.
2. **Hospedagem Gratuita ou Institucional:**
   * **GitHub Pages / Vercel / Netlify:** Basta subir a pasta `pacote_site_gpgov` diretamente — o site já funciona sem precisar instalar dependências ou servidores complexos.
   * **Servidor da Universidade:** Envie todos os arquivos via FTP/painel mantendo a estrutura das pastas `css/` e `assets/`.
3. **WordPress / Elementor / Wix:** Caso prefira montar em um construtor visual, utilize os arquivos da pasta `assets/`, importe as fontes **DM Sans** e **Plus Jakarta Sans** e aplique os códigos HEX da tabela acima.
