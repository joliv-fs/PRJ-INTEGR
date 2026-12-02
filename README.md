# Trampô – Chamou, resolveu!

Contrate os serviços de profissionais qualificados na região de Petrópolis – Rio de Janeiro com praticidade e segurança.

Projeto integrador desenvolvido por estudantes do curso Desenvolvedor Full Stack 2025/2026 do Senac/RJ, campus Petrópolis, sob orientação do professor Miguel Milagres.

## Funcionalidades

- Listar profissionais da região, com busca e filtros por especialidade e disponibilidade
- Ver os detalhes de um profissional
- Entrar em contato com o profissional direto pelo WhatsApp
- Cadastrar e editar o próprio perfil profissional, com validação dos dados

## Equipe

| Nome                   | Função                  |
| ---------------------- | ----------------------- |
| Gustavo Cachoeira      | Full-stack Developer    |
| Jandira Oliveira       | Back-end Developer      |
| Luiz Gustavo Felizardo | Full-stack Developer    |
| Thãmisa Romero         | UI/UX Designer          |
| Wesley Rodrigues       | Front-end Developer, QA |

## Tecnologias

- **Linguagens:** Java, JavaScript
- **API:** Spring Boot, Spring Data JPA/Hibernate, banco H2 em arquivo (H2 Console para conferir os dados)
- **App:** React Native com Expo, executado no Expo Go
- **Dados de teste do app:** JSON Server
- **Ambiente de desenvolvimento:** Java JDK 25.0.3, Node.js 24.11.0 LTS, Spring Boot 4.1.x, Expo SDK 57

## Como executar

### Pré-requisitos

- [Java JDK 25](https://jdk.java.net/)
- [Node.js 24 LTS](https://nodejs.org/)
- [Git](https://git-scm.com/)
- Aplicativo [Expo Go](https://expo.dev/go) no celular (ou um emulador)

### 1. Clonar o repositório

```bash
git clone https://github.com/joliv-fs/PRJ-INTEGR.git
cd PRJ-INTEGR
```

### 2. Iniciar a API

```bash
cd api
./mvnw spring-boot:run
```

No Windows, use `mvnw.cmd spring-boot:run`. A API sobe em `http://localhost:8080` e grava os dados em um arquivo H2, então eles continuam existindo depois de reiniciar. Com a API no ar, o H2 Console permite conferir as tabelas.

### 3. Iniciar o app

Em outro terminal:

```bash
cd app
npm install
npx expo start
```

Leia o QR code com o Expo Go (celular e computador na mesma rede).

### 4. Escolher a fonte de dados do app

O app tem dois serviços de acesso a dados, e o `api.js` usa o escolhido em `app/src/config.js`:

- `apiSpring.js`: acessa a API Spring Boot (passo 2).
- `apiJson.js`: acessa o JSON Server, usado com os dados de teste do app. Suba o JSON Server antes de usar essa fonte.

No celular, o endereço da API precisa ser o IP do computador na rede local, e não `localhost`. Ajuste isso em `app/src/config.js`.

## Estrutura do projeto

```text
PRJ-INTEGR/
├── api/                  # API em Java / Spring Boot
├── app/                  # App em React Native / Expo
└── README.md
```

### API

```text
api/src/main/java/br/com/trampo/
├── ApiApplication.java
├── CorsConfig.java                     # Liberação de CORS para o app
├── controller/
│   ├── ProfissionalController.java     # Consulta pública (lista, filtros, detalhe)
│   └── ProfissionalGestaoController.java  # Cadastro, edição e exclusão
├── dto/                                # Objetos de entrada e saída da API
├── exception/                          # Exceptions e tratamento global de erros
├── mappers/                            # Conversão entidade <-> DTO
├── model/                              # Profissional, Especialidade, Disponibilidade
├── repository/                         # Acesso ao banco (Spring Data JPA)
├── service/                            # Regras de negócio
└── util/                               # Utilitários (TextoUtil)
```

### App

```text
app/src/
├── app/                  # Telas e rotas (abas, detalhes)
├── components/           # Componentes reutilizáveis (CardProfissional, Botao, Chip...)
├── constants/            # Cores, fontes e opções
├── context/              # Estado global (MeuPerfilContext)
├── hooks/                # Hooks customizados (useCarregar e useVitrine)
├── services/             # Acesso à API (api.js, apiSpring.js, apiJson.js)
├── utils/                # Funções utilitárias (aviso, texto, whatsapp)
└── config.js             # Configuração do app
```

## Referência Visual (UI Kit)

![UI Kit do projeto Trampô](docs/ui-kit.jpg)

## Planejamento

O desenvolvimento foi organizado em milestones, issues e sub-issues:

| Milestone | Tema                                |
| --------- | ----------------------------------- |
| M0        | Planejamento e projeto Spring       |
| M1        | API de Profissional (gestão)        |
| M2        | Busca pública de profissionais      |
| M3        | App: lista e detalhes               |
| M4        | App: meu perfil (cadastro e edição) |
| M5        | Acabamento e publicação             |

## Licença

## Material de Apoio

- [Notion "Programador Full Stack"](https://app.notion.com/p/Programador-Full-Stack-2dfd5b39e29a80868828f042e43270db)
- [Notion "Receita de Projeto"](https://app.notion.com/p/Receita-de-Projeto-407d5b39e29a80fc80ece246a1ed5fd7)

## Ferramentas de Apoio

Parte da revisão de código, depuração de erros e implementação de validações de componentes contou com o auxílio do Claude (Anthropic), com revisão e testes realizados pela equipe.
