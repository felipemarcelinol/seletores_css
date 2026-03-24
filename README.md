# Projeto CSS - Seletores e Estilos

## 📌 CSS Interno
O CSS interno é quando usamos a tag `<style>` dentro do próprio arquivo HTML para estilizar a página. Ele serve para aplicar estilos diretamente naquela página específica.

Exemplo:
<style>
p {
  color: blue;
}
</style>

---

## 📌 CSS Externo
O CSS externo é quando criamos um arquivo separado (style.css) e conectamos ao HTML. Isso facilita a organização e reutilização.

Exemplo:
<link rel="stylesheet" href="style.css">

---

## 🎯 Seletores CSS

Seletores servem para escolher quais elementos serão estilizados.

### 1. Seletor de Tag
Aplica estilo a todas as tags iguais.

Exemplo:
p {
  color: red;
}

---

### 2. Seletor de Classe (.classe)
Aplica estilo a elementos com a mesma classe.

Exemplo:
.destaque {
  color: yellow;
}

---

### 3. Seletor de ID (#id)
Aplica estilo a um único elemento.

Exemplo:
#titulo {
  font-size: 30px;
}

---

### 4. Seletor Universal (*)
Aplica estilo a todos os elementos da página.

Exemplo:
* {
  margin: 0;
}

---

### 5. Seletor Descendente
Aplica estilo a elementos dentro de outros.

Exemplo:
div p {
  color: green;
}