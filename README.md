# Projeto Núcleo Filmes

Meu primeiro projeto para um cliente: a landing page da produtora Núcleo Filmes, feita só com HTML, CSS e JavaScript. O site está no ar em https://nucleofilmes.com.br.

![Página inicial do site Núcleo Filmes](https://user-images.githubusercontent.com/97835681/195875974-001db8b2-9610-4082-b217-30029b0b09f1.JPG)

## Tecnologias

- HTML e CSS (sem framework)
- JavaScript puro (`java/java.js`)
- Formulário de contato enviado pelo [FormSubmit](https://formsubmit.co), sem servidor próprio

## Como rodar

Não precisa instalar nada: abra o `Index.html` no navegador.

Se preferir um servidor local:

```bash
python3 -m http.server 8000   # depois acesse http://localhost:8000/Index.html
```

## Estrutura

```
Index.html      # página principal
Obrigado.html   # página exibida depois do envio do formulário
style/          # CSS, fontes e imagens
java/java.js    # interações da página
```
