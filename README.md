# debora-coura

Site do Espaço Débora Coura (plano Completo), publicado no GitHub Pages.

- `index.html` + `fotos/`: site final. Os dados (serviços, preços, endereço, fotos) ficam no topo do `<script>`.
- `planos/`: prévias dos 3 planos usadas na venda (fora do Google).

## Antes de lançar
1. Preencher os preços e o texto sobre ela.
2. Em `index.html`: `SITE.rascunho = false` e apagar a linha `<meta name="robots" content="noindex">`.

## Domínio próprio (ex.: deboracoura.com.br)
1. Registrar no registro.br e usar os servidores DNS do próprio Registro.br.
2. Na zona DNS do domínio, criar:
   - `A` (raiz) → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - `AAAA` (raiz) → 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
   - `CNAME` `www` → juanbalaquente.github.io
3. Criar o arquivo `CNAME` na raiz do repositório com uma linha: `deboracoura.com.br`
   (ou em Settings → Pages → Custom domain).
4. Quando o certificado sair, marcar "Enforce HTTPS" em Settings → Pages.
