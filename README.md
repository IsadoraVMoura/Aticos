<div align="center">

# 🏆 ATICOS

### Descubra o melhor lugar na cidade

App de descoberta de eventos, bares e lazer com  
geolocalização em tempo real e feed social.

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white)](https://supabase.com)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat&logo=leaflet&logoColor=white)](https://leafletjs.com)
[![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)]()

> 🚧 Demo em desenvolvimento — screenshots em breve

</div>

---

## O problema

Hoje, para saber o que fazer à noite em Salvador,
você precisa abrir 4 apps diferentes — Google Maps,
Instagram, Sympla e WhatsApp.

**O Aticos centraliza tudo em um lugar só.**

---

## O que é

Combinação de:
- 📍 **Geolocalização** estilo Uber — veja o que está ao redor agora
- 📸 **Feed social** estilo Instagram — posts de influencers locais
- 🎉 **Descoberta ampla** — não só eventos com ingresso, mas bares e rolês

---

## Origem acadêmica — Algoritmo BFS

Este projeto nasceu de um trabalho acadêmico na
**UNIRUY Wyden** sobre *Técnicas de Busca em Grafos*
aplicadas a localização de eventos.

O algoritmo **BFS (Busca em Largura)** percorre
os locais a partir da posição do usuário em ondas,
visitando todos dentro do raio definido e ordenando
pelo score composto:

| Critério | Como funciona | Lógica |
|---|---|---|
| Distância | km até o local | Menor = melhor |
| Avaliação | invertida — nota 5 vira peso 1 | Menor = melhor |
| Tipo de evento | 0 se corresponde, 1 se não | Menor = melhor |
| **Score total** | **soma dos 3 critérios** | **Menor = melhor** |

**Exemplo real com locais de Salvador, BA:**

| Local | Distância | Avaliação | Tipo | Score |
|---|---|---|---|---|
| Bambooi Gastrobar | 1,2 | 1,2 | 0 | **2,4** 🥇 |
| Bar Tô de Boa | 1,5 | 1,2 | 0 | **2,7** |
| Costela do Chefinho | 1,4 | 1,4 | 0 | **2,8** |
| Zap Bar e Petiscaria | 1,4 | 1,0 | 1 | **3,4** |
| Parque Pituaçu | 3,2 | 1,8 | 1 | **6,0** |

---

## Funcionalidades

- [x] Mapa interativo com locais próximos (PostGIS)
- [x] Filtros por vibe (samba, happy hour, ao vivo...)
- [x] Score BFS — ranqueamento por algoritmo de grafos
- [ ] Feed social com posts vinculados a locais
- [ ] Sistema de avaliações e check-in
- [ ] Curadoria temporal — "Quinta-feira bombando 🔥"
- [ ] Recomendação personalizada por histórico
- [ ] Notificações de eventos em locais salvos

---

## Stack

| Camada | Tecnologia | Por quê |
|---|---|---|
| Frontend | HTML + CSS ++ JavaScript | Base sólida sem overhead |
| Backend | Python + FastAPI | Stack atual + documentação automática |
| Banco | Supabase (PostgreSQL + PostGIS) | Geolocalização nativa + free tier |
| Mapa | Leaflet.js + OpenStreetMap | 100% gratuito |
| Auth | Supabase Auth | JWT pronto |
| Deploy API | Railway | CI/CD automático via GitHub |
| Deploy Web | Vercel | CDN global + free tier |

---

## Como rodar localmente

**Pré-requisitos:** Python 3.11+ e conta no [Supabase](https://supabase.com)

```bash
git clone https://github.com/IsadoraVMoura/aticos.git
cd aticos
```

### Backend
```bash
cd backend
pip install -r requirements.txt
cp .env.example .env
uvicorn main:app --reload
```

- API: `http://localhost:8000`
- Documentação: `http://localhost:8000/docs`

### Frontend
```bash
cd frontend
# Abra index.html no navegador
# ou use Live Server no VS Code
```

---

## Estrutura do projeto

```bash
aticos/
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   ├── .env.example
│   ├── routes/
│   │   ├── places.py
│   │   └── events.py
│   └── database/
│       └── connection.py
├── frontend/
│   ├── index.html
│   ├── css/style.css
│   └── js/
│       ├── map.js
│       └── api.js
└── docs/
    ├── PRD.md
    └── assets/
        └── demo.gif
```

## Autora

<div align="center">

**Isadora Moura**  
*Desenvolvedora Full Stack em formação · Futura PO*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/isadora-cmoura)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=flat&logo=github&logoColor=white)](https://github.com/IsadoraVMoura)

---
Feito com 💛 em Salvador, BA · 2026

</div>