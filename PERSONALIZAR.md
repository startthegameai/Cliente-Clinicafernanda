# Guia de Personalização — Clínica Estética Fernanda Rodrigues

## Informações para Substituir no index.html

### 1. Número de WhatsApp
Busque por `5522999999999` e substitua pelo número real (com DDI+DDD+número).

### 2. Endereço
Localize `Rua [Endereço Completo]` e `[CEP]` e preencha com o endereço real.

### 3. E-mail
Substitua `contato@clinicafernandarodrigues.com.br` pelo e-mail real.

### 4. CNPJ
Substitua `[00.000.000/0001-00]` pelo CNPJ real.

### 5. Instagram
Substitua o `href="#"` do link do Instagram pelo link real do perfil.
Substitua `@fernandarodrigues.estetica` pelo @ correto.

### 6. Google Maps
No HTML, localize o bloco `<!-- Substituir por: -->` e descomente o `<iframe>` 
com o link embed do Google Maps para o endereço real.

---

## Imagens para Adicionar (pasta /img)

| Arquivo             | Onde usar                          | Tamanho recomendado |
|---------------------|------------------------------------|---------------------|
| `hero-bg.jpg`       | Fundo da seção principal (hero)    | 1920×1080px         |
| `dra-fernanda.jpg`  | Seção "Sobre a Dra. Fernanda"      | 600×800px           |
| `clinica.jpg`       | Seção de problema/desejo           | 600×800px           |
| `antes-depois-1.jpg`| Grade Antes & Depois               | 400×550px (cada)    |
| `antes-depois-2.jpg`| Grade Antes & Depois               | 400×550px           |
| `antes-depois-3.jpg`| Grade Antes & Depois               | 400×550px           |

### Como inserir as fotos:
1. Salve as imagens na pasta `/img`
2. Substitua os blocos `<div class="pain__img-placeholder">` por `<img src="img/nome-da-foto.jpg" alt="Descrição da imagem" />`

---

## Personalização de Cores (style.css — linha 5)

```css
--gold: #b8976a;       /* Dourado principal */
--gold-light: #d4b896; /* Dourado claro */
--gold-dark: #8a6d48;  /* Dourado escuro */
--cream: #faf6f1;      /* Fundo creme claro */
--dark: #1a1614;       /* Fundo escuro */
```

---

## SEO — Meta Tags

No `<head>` do `index.html`:
- Atualize a `og:image` com a URL da imagem principal depois de publicar
- Adicione o Google Analytics / Tag Manager se necessário

---

## Deploy

Para publicar, suba os 3 arquivos + pasta `/img` para o servidor:
- `index.html`
- `style.css`
- `script.js`
- `img/` (com todas as fotos)
