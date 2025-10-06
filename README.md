# 🧙‍♂️ Dank Dungeon — Plataforma RPG Completa (Frontend + Backend)

Este repositório contém **todo o ambiente do projeto Dank Dungeon**, incluindo:

- **Frontend (Angular 20 + PrimeNG)**
- **Backend (FastAPI + MongoDB + ChromaDB + Gemini API)**
- **Ambiente de containers com Docker Compose**

Repositórios separados de front e back-end:

[Back-end](https://github.com/Liuth16/fastapi-backend)

[Front-end](https://github.com/Liuth16/rpg-frontend-angular)

## 🚀 Como executar

Certifique-se de ter o **Docker** e o **Docker Compose** instalados em seu computador.

### Passos

1. Clone este repositório:
   ```bash
   git clone
   cd projeto-rpg
   ```

# ⚙️ Tecnologias Utilizadas

## 🖥️ Frontend

- **Angular 20**
- **PrimeNG**
- **TailwindCSS**
- **Signals** e **componentes standalone**
- **Reactive Forms**
- **Auth Guard** e **Interceptor**

## ⚙️ Backend

- **FastAPI** (Python 3.12)
- **Beanie ODM** + **MongoDB**
- **ChromaDB** (armazenamento vetorial)
- **Gemini API** (Google GenAI)
- **Sentence Transformers** (embeddings + reranker)

---

# 🧩 Funcionalidades Principais

- Login e registro de usuários
- Criação e gerenciamento de personagens
- Campanhas com narrativa infinita e combate determinístico
- Sistema de combate narrativo com LLM
- Persistência de turnos e contexto em memória vetorial
- Interface visual moderna e responsiva

---

# 🧰 Requisitos

- **Docker** e **Docker Compose** instalados
- **Gemini API key** válida (pode ser obtida gratuitamente [Aqui](https://aistudio.google.com/apikey))

Defina as variáveis de ambiente para a chave da Gemini API no arquivo .env em fastapi-backend:

```bash
GEMINI_API_KEY=sua_key_aqui
```
