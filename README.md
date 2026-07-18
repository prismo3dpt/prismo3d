# Prismo3D.PT — site

Site estático (HTML/CSS/JS puro), pronto para o GitHub Pages. Sem build, sem dependências.

## 1. Já está pronto: o teu logo

O teu logo (`PRISMO — Bring.Ideas.To.Life`) já está aplicado no cabeçalho, no rodapé e como ícone do separador do browser (favicon). A paleta de cores de todo o site (preto quase-navy + âmbar) foi extraída diretamente do teu logo, para tudo ficar consistente.

Os ficheiros já incluídos em `images/`:
- `logo-lockup.png` — versão recortada, usada no cabeçalho e rodapé
- `logo-mark.png` — logo original completo, usado como favicon

Não precisas de mexer nisto — já está a funcionar.

## 2. Antes de publicar — 2 coisas a mudar

### a) O teu email no formulário
Abre `index.html`, procura por:

```
action="https://formsubmit.co/SUBSTITUIR_PELO_TEU_EMAIL@exemplo.com"
```

e troca pelo teu email real. Usa o [FormSubmit](https://formsubmit.co) — é gratuito, não precisa de conta nem de backend. **Na primeira vez** que alguém submeter o formulário, o FormSubmit envia-te um email a pedir para confirmares o teu endereço (clica no link). A partir daí, todas as encomendas chegam-te diretamente à caixa de entrada.

### b) O teu link de Instagram
Se o teu utilizador for diferente de `prismo3d.pt`, substitui em todos os sítios:

```
https://instagram.com/prismo3d.pt
```

(há 3 ocorrências: menu, secção de encomendas e rodapé).

### c) As fotos dos teus trabalhos
Neste momento a secção "Os meus trabalhos" tem 6 cartões com ícones/placeholders — não são fotos reais. Para pores as tuas peças:

1. Tira boas fotos das peças (fundo neutro, boa luz natural resulta muito bem para impressões 3D).
2. Coloca-as na pasta `images/` (ex: `images/vaso-01.jpg`).
3. Em `index.html`, dentro de cada `<article class="piece">`, troca:
   ```html
   <div class="piece-visual"><span class="piece-icon">◈</span></div>
   ```
   por:
   ```html
   <div class="piece-visual"><img src="images/vaso-01.jpg" alt="Vaso impresso em 3D"></div>
   ```
4. Duplica o bloco `<article class="piece">...</article>` para cada peça nova que quiseres adicionar — o grid ajusta-se automaticamente.

Podes apagar o cartão "A tua ideia" ou mantê-lo como convite a pedidos personalizados.

## 3. Publicar no GitHub Pages

1. Cria um repositório novo no GitHub (pode ser público), por exemplo `prismo3d-site`.
2. Faz upload destes ficheiros (`index.html`, `style.css`, `script.js`, pasta `images/`) para esse repositório — podes arrastar os ficheiros diretamente na página do GitHub ("Add file" → "Upload files"), sem precisares de linha de comandos.
3. Vai a **Settings** → **Pages** (barra lateral esquerda).
4. Em "Source", escolhe **Deploy from a branch**, seleciona a branch `main` e a pasta `/ (root)`. Guarda.
5. Ao fim de 1–2 minutos, o site fica disponível em:
   `https://<o-teu-utilizador>.github.io/<nome-do-repositorio>/`

### Domínio próprio (opcional, ex: prismo3d.pt)
Se mais tarde comprares o domínio `prismo3d.pt`, em **Settings → Pages → Custom domain** escreves `prismo3d.pt` e configuras os registos DNS conforme a [documentação do GitHub Pages](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site). Não é obrigatório — o link `github.io` já funciona perfeitamente para começar.

## 4. Estrutura do site

O site tem apenas duas secções de conteúdo, como pediste:
- **Os meus trabalhos** — galeria com as tuas peças (`#portfolio`)
- **Fazer uma encomenda** — Instagram ou formulário por email (`#encomendas`)

mais o cabeçalho (hero) com apresentação e specs da impressora, e o rodapé.

## 5. Estrutura dos ficheiros

```
prismo3d/
├── index.html      → conteúdo e estrutura do site
├── style.css        → toda a identidade visual (cores, tipografia, layout)
├── script.js         → menu móvel + ano automático no rodapé
├── images/           → onde colocas as fotos das peças
└── README.md         → este ficheiro
```

## 6. Testar localmente antes de publicar

Basta abrir o `index.html` diretamente no browser (duplo clique). Como não há backend, funciona sem servidor — só o formulário precisa de estar online (FormSubmit) para ser testado por completo.
