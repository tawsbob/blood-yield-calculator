# Calculadora de juros compostos (Blood)

Aplicativo desktop nativo em [Blood](https://blood-lang.org/) com interface [Blood UI](https://github.com/anomalyco/blood/tree/dev/pkg/ui). Simula juros compostos com a fórmula `montante_n = montante_{n-1} × (1 + taxa/100)`.

## Requisitos (macOS, Apple Silicon)

- macOS 15 ou superior (arm64)
- [Xcode Command Line Tools](https://developer.apple.com/xcode/resources/) **16.3 ou mais recente** (necessário para o pacote `ui`)

```bash
xcode-select --install
clang --version
```

## Instalar o toolchain Blood

```bash
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

Para manter o `blood` no PATH em novos terminais, adicione a linha `export PATH="$HOME/.blood/bin:$PATH"` ao seu `~/.zshrc` (ou `~/.bashrc`).

Atualizar depois:

```bash
blood update
```

## Clonar e dependências

```bash
git clone https://github.com/tawsbob/blood-yield-calculator.git
cd blood-yield-calculator
export PATH="$HOME/.blood/bin:$PATH"
blood pkg fetch
```

## Testes

A lógica de cálculo fica em `yield_calc.blood`; os testes em `yield_calc_tests.blood`.

```bash
blood test
blood check
blood lint
```

## Compilar e executar

```bash
blood build -o ./blood-yield-calculator
./blood-yield-calculator
```

Ou, sem gerar binário:

```bash
blood run
```

## Uso

1. **Banca inicial** — valor inicial (≥ 0).
2. **Taxa de juros (%)** — taxa por iteração (ex.: `2` = 2%).
3. **Iterações** — número inteiro de períodos (≥ 0, máx. 10 000).

Toque em **Calcular** para ver o montante final, o lucro total e a tabela iteração a iteração. Valores monetários são tratados como **dólares americanos (USD)** e exibidos no formato `$10,000` / `$104,013` (arredondamento ao dólar mais próximo só na interface; o cálculo interno mantém precisão `f64`).

## Estrutura do projeto

| Arquivo | Função |
|---------|--------|
| `yield_calc.blood` | Validação e simulação (sem UI) |
| `usd_format.blood` | Formatação USD para exibição |
| `yield_calc_tests.blood` | Testes unitários do cálculo |
| `usd_format_tests.blood` | Testes da formatação USD |
| `main.blood` | Interface Blood UI |
| `package.blood` | Manifesto do pacote e dependências `ui` / `ui.app` |

## Referências

- [Blood — repositório e guias](https://github.com/anomalyco/blood)
- [Diretório da comunidade](https://buildwithblood.com/) — projetos GUI e exemplos (Smoo, bloodcharts, etc.)
- Documentação UI: `blood guide ui` após instalar o toolchain