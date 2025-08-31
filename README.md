[README.txt](https://github.com/user-attachments/files/22061817/README.txt)
PIAUI CITY — Site estático
==========================

Como usar (VPS Windows ou Linux):
1) Copie o arquivo `index.html` para a pasta pública do seu servidor web.
   - Ex.: Nginx/Apache (Linux): /var/www/html/
   - Ex.: IIS (Windows): C:\inetpub\wwwroot\
   - Ou apenas abra o `index.html` direto no navegador para testar.

2) O site usa assets externos (Google Fonts, Font Awesome e imagens em i.bb.co).
   Não é necessário baixar nada extra para funcionar.

3) Para mudar o link do Discord, edite a constante DISCORD_URL no topo dos <script>.

Observação:
- A loja é demonstrativa (client-side). Para checkout real, será preciso um backend.
