WYOMING TURISMO — PROJETO PARA TURISTAS BRASILEIROS

VISÃO GERAL
Este projeto apresenta o estado de Wyoming (EUA) como destino turístico para brasileiros, com foco em natureza, cultura, gastronomia e bem-estar. 
Inclui guia digital, aplicação Flask, mapa turístico ilustrado e proposta de patrocínio (ex.: doTERRA).

FUNCIONALIDADES
- Guia turístico em HTML (/guia)
- API REST em JSON (/api/guia)
- Layout com áreas reservadas para patrocinadores
- Mapa turístico ilustrado
- Preparado para deploy via GitHub + Render

```
/WyomingTurismo/
├── app.py
├── wyoming_turismo.json
├── requirements.txt
├── Procfile
├── setup_wyoming_app.bat
├── /templates/
│   ├── base.html
│   └── guia.html
├── /static/
│   ├── style.css
│   └── mapa_wyoming.png
```
'''

INSTALAÇÃO LOCAL
- Execute: setup_wyoming_app.bat
- Ative ambiente: call venv\Scripts\activate
- Inicie servidor: python app.py

DEPLOY VIA GITHUB + RENDER
1. Crie repositório público no GitHub (WyomingTurismo).
2. Faça upload dos arquivos do projeto.
3. Crie conta no Render e conecte ao GitHub.
4. Configure Web Service:
   - Environment: Python 3.11
   - Build Command: pip install -r requirements.txt
   - Start Command: gunicorn app:app
5. Render fará deploy automático.
6. Acesse a URL gerada (ex.: https://wyomingturismo.onrender.com).

ROTAS
- /guia → Exibe guia turístico em HTML
- /api/guia → Retorna JSON com dados turísticos

PATROCÍNIO DOTERRA
Proposta estruturada com foco em:
- Turismo de bem-estar
- Cultura e gastronomia
- Filatelia e numismática
- Artesanato local
Contrapartidas: banners, artigos patrocinados, integração temática.

CONTATO
Renato — idealizador do projeto
Email: [terigan@gmail.com]
LinkedIn: [www.linkedin.com/in/renato-travassos]

LICENÇA
Projeto aberto para fins educacionais e culturais.
