# 🧮 Calculadora de Precificação Artesanal

Uma calculadora web leve, responsiva e 100% offline (arquivo único) para precificar produtos artesanais e personalizados. Ideal para quem precisa calcular o preço de venda considerando custos diretos, tempo de produção, valor da hora técnica e margem de lucro líquida.

> 💡 *Dica: adicione aqui um print da tela (ex: `![Preview](.github/cover.png)`) para deixar o repositório ainda mais bonito.*

---

## ✨ Funcionalidades

- **Custos diretos editáveis:** ajuste facilmente o valor do produto base, materiais gerais (tinta, pincel, embalagem, etc.), frete e juros do cartão.
- **Sliders em tempo real:** controle o tempo de produção (em minutos), o valor da sua hora de trabalho e a margem de lucro desejada com atualização instantânea.
- **KPIs de resumo:** visualização clara do **Preço de Venda**, **Custo Total**, **Lucro Líquido** e **Ganho Total** (mão de obra + lucro).
- **Composição visual do preço:** barra empilhada e lista detalhada mostrando exatamente qual porcentagem do preço final corresponde a cada custo.
- **Alerta inteligente:** aviso automático quando frete e juros ultrapassam 20% dos custos diretos.
- **Praticidade:** botões para **Copiar resumo** (pronto para colar no WhatsApp ou anotações) e **Resetar padrão**.

---

## 📐 Como o cálculo funciona

A ferramenta calcula o preço de venda aplicando a margem de lucro diretamente sobre o valor final (markup divisor), garantindo que a margem não seja corroída:

$$\text{Mão de Obra} = \left(\frac{\text{Tempo em minutos}}{60}\right) \times \text{Valor da Hora}$$

$$\text{Custo Total} = \text{Produto} + \text{Materiais Gerais} + \text{Frete} + \text{Juros} + \text{Mão de Obra}$$

$$\text{Preço de Venda} = \frac{\text{Custo Total}}{1 - \frac{\text{Margem (\%)}}{100}}$$

---

## 🚀 Como usar

Como o projeto foi feito em um único arquivo autocontido, não precisa instalar dependências nem rodar servidor:

1. Faça o clone do repositório ou baixe o arquivo `calculadora-precificacao.html`:
   ```bash
   git clone https://github.com/seu-usuario/seu-repositorio.git
   ```
2. Abra o arquivo `calculadora-precificacao.html` diretamente no seu navegador.

---

## 🛠️ Tecnologias

- **HTML5**
- **CSS3** (Dark mode nativo, Flexbox e CSS Grid)
- **JavaScript (Vanilla)**

---

## 📄 Licença

Este projeto está sob a licença MIT. Sinta-se à vontade para usar, modificar e adaptar para a sua necessidade.
