# Factory Layout — OpenUSD

Projeto prático desenvolvido durante o curso **Fundamentals of Working with OpenUSD**, utilizando o **NVIDIA Omniverse USD Composer**. O objetivo é construir um ativo reutilizável, configurar variantes de materiais e montar uma cena completa de fábrica utilizando camadas (*sublayers*) e referências não destrutivas.

## Estrutura do Projeto

- **`Assets/`** — Componentes e arquivos base do projeto, incluindo o ativo *Welding Locker* (`Welding_locker.usda`, `content.usda`, `geometry.usdc`, `looks.usd`).
- **`Factory_Layout/`** — Cena principal da fábrica e suas camadas organizadas (`Factory_Layout.usda`, `Building.usda`, `Equipment.usda`, `Layouts.usda`, `Proposal_A.usda`).
- **`Assemblies/`** — Montagens e conjuntos reutilizáveis usados na cena.
- **`Materials/`** — Bibliotecas e definições de materiais aplicadas aos ativos.

---

## O que foi construído

### Módulo 1 — Componente *Welding Locker*
- Organização da geometria (`geometry.usdc`) e dos materiais (`looks.usd` como *Authoring Layer*).
- Aplicação de materiais a partir da biblioteca `Materials_Samples.usd`.
- Configuração do arquivo principal (`Welding_locker.usda`) com **Payload**, **Kind** (`Component`) e metadados.

### Módulo 2 — Variantes e LIVRPs
- Criação do *Variant Set* `Looks` com as opções **`Painted`** e **`Steel`** no arquivo `content.usda`.
- Resolução de precedência de composição seguindo a regra **LIVRPs** (*Local, Inherits, VariantSets, References, Payloads, Specializes*).
- Exposição das variantes no componente principal para uso na cena.

### Módulo 3 — Agregação da Cena (*Factory Layout*)
- Cena base `Factory_Layout.usda` configurada com eixo **Z** (*World Axis*) e iluminação da cena (*Stage Lights*).
- **`Building.usda`**: estrutura da fábrica organizada em um *Scope* (`Building`) com referências modulares (piso, paredes e linhas pintadas).
- **`Equipment.usda`**: equipamentos agrupados no *Scope* `Equipment`:
  - `Lockers` (`Lockers.usda` / `Welding_locker.usda`)
  - `Walkway` (`Factory_Floor_Walkways.usda`)
  - `Hood_Rack` (`HoodRack.usda`)
  - `Welding_Line` (`Welding_Assembly_Animated.usda`, rotacionada em 90° no eixo Z)
- **`Layouts.usda`**: sublayer isolada para posicionar os armários perto da parede e aplicar a variante `Painted` sem alterar a camada base de equipamentos.
- **`Proposal_A.usda`**: sublayer de proposta alternativa com os armários rotacionados de costas para a parede e alteração de variante `Looks`.

### Teste de Composição e Silenciamento de Camadas
- Teste de **Mute / Unmute** na sublayer `Proposal_A` (trocando a *Authoring Layer*, já que a camada ativa não pode ser silenciada).
- Descarregamento do **Payload** da `Welding Line` para facilitar a visualização da área.
- Silenciamento da sublayer `Layouts` mantendo `Proposal_A` ativa, observando que as alterações de `Proposal_A` continuam aplicadas de forma independente.

---

## Ferramentas Utilizadas
- **OpenUSD** (Universal Scene Description)
- **NVIDIA Omniverse USD Composer**
- **GitHub Desktop** (versionamento e envio do repositório com os mais de 300 arquivos do projeto)
