# Luckk-Web

Landing page da **Luckk Construções** (Luckk Serviços de Obras de Construção Civil LTDA, CNPJ 32.152.072/0001-40): construção civil e infraestrutura de médio e grande porte.

Site estático de uma página, feito pela Vele com as fotos reais das obras da Luckk.

## Estrutura

```
index.html                     página única (textos, SEO, dados estruturados, formulário → WhatsApp)
css/                           CSS do site (versões .min) + custom.css (estilos da LUCKK)
js/                            jQuery, bibliotecas (vendors) e main.js
fonts/                         fontes de ícones
images/obras/                  fotos das obras (otimizadas, até 1600 px)
images/destaque.svg            sublinhado laranja dos títulos
images/favicon.svg             ícone da aba
```

## Rodar localmente

```bash
python -m http.server 8766
# abrir http://localhost:8766
```

## Contato usado no site

- WhatsApp: (11) 94383-0332 (botões e formulário abrem `wa.me/5511943830332` com a mensagem pronta)
- E-mail: lucckconstrucoes@gmail.com
- Instagram: @luckkconstrucoes

## Pendências antes de publicar

- Domínio `luckkconstrucoes.com.br`: o acesso ao Registro.br está sendo recuperado.
- Quando o domínio estiver no ar: colocar `<link rel="canonical">` e trocar o `og:image` por URL absoluta (marcado no `<head>`).
- Ao apontar o DNS para o site, **manter** os registros MX/SPF/TXT do Zoho Mail.
- Confirmar com o cliente os números da seção "Construtora com atuação em todo o Brasil" e o e-mail oficial.
