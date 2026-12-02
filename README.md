# LeiaFácil — Extensão de navegador com WXT + React
Sistema que ajuda a ler e entender o conteúdo do portal de legislação municipal usando IA generativa.

<p align="center">
  <img src="./lei-facil-extension/public/leiaFacil.jpeg" alt="Capa do Projeto" width="400"/>
</p>


# Sobre
 
O LeiaFácil é uma extensão para o portal de legislação municipal de São Paulo ([legislacao.prefeitura.sp.gov.br](https://legislacao.prefeitura.sp.gov.br)). O objetivo é democratizar o acesso à informação jurídica, traduzindo textos de leis para uma linguagem que qualquer pessoa consiga entender.
 
Foi desenvolvido no programa **Melhores Práticas de Estágio**, dentro do tema **"São Paulo Plural"**: acessibilidade para pessoas sem formação jurídica, idosos e pessoas com baixa escolaridade.
 
## ⚖️ Aviso legal
 
As simplificações geradas por IA são um **apoio à compreensão** e **não substituem assessoria jurídica profissional**. Use com responsabilidade.
 
---
 
## ✨ Funcionalidades
 
Ao abrir uma lei no portal, a extensão injeta um botão **"Simplificar"**. Ao clicar, o popup mostra o resultado em três abas:
 
| Aba | O que mostra |
|-----|--------------|
| **Linguagem simples** | Resumo e explicação do conteúdo da lei em palavras acessíveis |
| **Pontos principais** | Lista dos pontos mais importantes da legislação |
| **O que muda pra mim?** | Impacto prático na vida do cidadão (carregada sob demanda, com uma segunda chamada à API) |
 
Outros recursos:
 
* **Cache local**: resultados ficam salvos em `chrome.storage.local`, indexados por um identificador estável da norma, para evitar chamadas repetidas à IA.
* **Cache versionado**: cada entrada guarda a `versaoDoPrompt` usada. Quando o prompt muda, o resultado antigo deixa de valer.
* **Limite de entradas**: o cache usa política LRU para não crescer sem controle.
---
 
## 🛠️ Stack
 
**Frontend**
* [WXT](https://wxt.dev/): build tool para extensões (Manifest V3)
* [React 19](https://react.dev/) e TypeScript
* [Lucide React](https://lucide.dev/): ícones
* [Vitest](https://vitest.dev/): testes, com mocks das APIs do Chrome
**Backend**
* [Go 1.25+](https://golang.org/): servidor HTTP com `net/http`
* [Google Gemini API](https://ai.google.dev/): simplificação de texto
* `github.com/joho/godotenv`: variáveis de ambiente
> Existe um cliente para a **DeepSeek API** no código como alternativa de provedor, mas ele ainda não está integrado aos endpoints ativos. Veja o [Roadmap](#-roadmap).
 
---
 
## 🚀 Como rodar localmente
 
### Pré-requisitos
 
* Node.js 18+ e npm
* Go 1.25+
* Chave de API do Google Gemini ([aistudio.google.com](https://aistudio.google.com))
### Instalação
 
```bash
git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git  
cd SEU-REPOSITORIO
 
# Frontend
cd lei-facil-extension
npm install
 
# Backend
cd ../lei-facil-backend
go mod download
```
 
### Backend
 
1. Configure as variáveis de ambiente:
```bash
cd lei-facil-backend
cp .env.example .env
# edite o .env e preencha GEMINI_API_KEY
```
 
2. Inicie o servidor:
```bash
go run ./cmd/main.go
```
 
O servidor fica disponível em `http://localhost:8000`.
 
### Frontend (com hot reload)
 
```bash
cd lei-facil-extension
npm run dev
```
 
O navegador abre em `chrome://extensions` com a extensão carregada e hot reload ativo.
 
### Build de produção
 
```bash
# Frontend: o bundle sai em .output/chrome-mv3/ (Chrome) ou .output/firefox-mv3/ (Firefox)
cd lei-facil-extension
npm run build
 
# Backend
cd lei-facil-backend
go build -o lei-facil ./cmd/main.go
./lei-facil
```
 
Com Docker:
 
```bash
docker build -t lei-facil-backend .
docker run -p 8000:8000 -e GEMINI_API_KEY=sua_chave_aqui lei-facil-backend
```
 
### Carregar a extensão no Chrome
 
1. Abra `chrome://extensions`
2. Ative o **Modo do desenvolvedor**
3. Clique em **Carregar sem compactação**
4. Selecione a pasta `lei-facil-extension/.output/chrome-mv3`
---
 
## 🔑 Variáveis de ambiente
 
Arquivo `lei-facil-backend/.env` (nunca faça commit dele):
 
```env
# Obter em https://aistudio.google.com/apikey
GEMINI_API_KEY=sua_chave_aqui
 
# Porta do servidor (padrão: 8000)
PORT=8000
 
# Origem CORS permitida: chrome-extension://ID_DA_EXTENSAO
# O ID aparece em chrome://extensions depois de instalar a extensão
ALLOWED_ORIGIN=chrome-extension://id_da_extensao
```
 
---
 
## 📡 API do backend
 
A documentação completa dos endpoints está em [`lei-facil-backend/CONTRATO_API.md`](lei-facil-backend/CONTRATO_API.md). Resumo:
 
### `POST /simplificar`
 
Simplifica o texto da lei.
 
```json
// Request
{ "text": "Artigo 1º - Esta Lei dispõe sobre..." }
 
// Response
{
  "resumo": "Em palavras simples: esta lei trata sobre...",
  "corpo": "Explicação acessível do conteúdo...",
  "pontos": ["Ponto importante 1", "Ponto importante 2"]
}
```
 
* Campo `text` obrigatório.
* Limite de validação: 50.000 caracteres (HTTP 400 se inválido).
* ⚠️ Textos muito longos ainda podem falhar por timeout na chamada ao Gemini. A solução está planejada no [Roadmap](#-roadmap).
### `POST /o-que-muda`
 
Analisa o impacto prático da lei na vida do cidadão.
 
```json
// Request
{ "text": "Artigo 1º - Esta Lei dispõe sobre..." }
 
// Response
{
  "resumo": "Impacto geral da lei...",
  "corpo": "Como essa lei afeta sua vida no dia a dia..."
}
```
 
---
 
## 📁 Estrutura do projeto
 
```
LeiaFacil/
├── lei-facil-extension/              # Extensão (WXT + React + TypeScript)
│   ├── public/icons/                 # Ícones da extensão
│   ├── entrypoints/
│   │   ├── background.ts             # Service worker: guarda o conteúdo extraído e abre o popup
│   │   ├── content.ts                # Injeta o botão "Simplificar" e extrai o texto da lei
│   │   └── popup/                    # Interface do popup (React)
│   │       ├── App.tsx               # Componente raiz, estado global do popup
│   │       ├── main.tsx              # Entry point
│   │       ├── types.ts              # Tipos compartilhados
│   │       ├── components/           # Header, TabBar, TabsContainer, abas de conteúdo,
│   │       │                         # estados (Initial, Loading, Result, Error), TextoFormatado
│   │       ├── hooks/
│   │       │   ├── useSimplificar.ts     # Chamadas ao backend e controle das abas
│   │       │   ├── useConteudoPagina.ts  # Recupera o conteúdo extraído do background
│   │       │   └── useCache.ts           # Cache em chrome.storage.local, com versaoDoPrompt e LRU
│   │       └── utils/formatacao.tsx  # Funções de formatação
│   ├── wxt.config.ts
│   └── package.json
│
├── lei-facil-backend/                # Backend em Go
│   ├── cmd/main.go                   # Servidor, CORS, rotas e .env
│   ├── internal/
│   │   ├── handler/                  # Endpoints HTTP e validação (simplificar.go + testes)
│   │   ├── gemini/                   # Cliente Gemini: Simplify, SimplifyStructured, AnalyzeImpact
│   │   └── deepseek/                 # Cliente DeepSeek (experimental, não integrado)
│   ├── Dockerfile                    # Build multi-stage para produção
│   ├── .env.example
│   └── CONTRATO_API.md               # Documentação dos endpoints
│
├── docs/img/                         # Banner, GIF e screenshots do README
└── README.md
```
 
---
 
## 🧪 Testes
 
**Backend (Go)**
 
```bash
cd lei-facil-backend
go test ./...
```
 
Cobre os handlers HTTP e o cliente Gemini (com mocks HTTP).
 
**Frontend (Vitest)**
 
```bash
cd lei-facil-extension
npx vitest
```
 
Os testes usam mocks das APIs do Chrome (como `chrome.storage`).
 
---

 
## 💡 Como contribuir
 
Contribuições são bem-vindas. Se encontrou um bug ou tem uma ideia de melhoria:
 
1. Abra uma [Issue](https://github.com/SEU-USUARIO/SEU-REPOSITORIO/issues)
2. Faça um fork e crie uma branch (`git checkout -b feature/sua-feature`)
3. Faça o commit (`git commit -m 'Add: sua feature'`)
4. Faça o push (`git push origin feature/sua-feature`)
5. Abra um Pull Request