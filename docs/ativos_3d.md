# Ativos 3D (preservados, fora do escopo da entrega da Legna)

**Decisão (2026-11-30):** reconstrução e visualização 3D estão **fora do escopo** do produto da Legna. Os ativos abaixo **não são integrados** ao motor de leitura/cálculo nem à interface da Legna, **não são apagados** e ficam isolados e documentados, para possível reutilização comercial futura em outras marcenarias.

## Onde estão
- Repositório **privado** `5anti4g0Jp/Legna-scanner`, branch **`marcenaria-3d`** (ponta `6b0e43d`, 10 commits de 2026-11-12, 68 arquivos).
- Link: https://github.com/5anti4g0Jp/Legna-scanner/tree/marcenaria-3d
- A branch `main` desse repositório está **vazia** (commit único `ce043bb`, "Projeto removido"). **Apagar ou "limpar" o repositório inteiro apagaria o 3D.** Não excluir o repositório nem a branch `marcenaria-3d` sem autorização expressa.
- Nada foi copiado para este repositório (`legna-marcenaria`); este documento só descreve e aponta.

## Conteúdo (por pasta)
| Pasta | O que é |
|---|---|
| `marcenaria-3d/src2/` | Visualizador 3D adaptativo (Three.js 0.170) com leitor de PDF no navegador (pdf.js 3.11), 7 modelos de exemplo, texturas das chapas (tauari, areia, salvia, tijolo) e `gerar_exemplos2.py` |
| `marcenaria-3d/site/index.html` | Build pronto (HTML único, ~2,2 MB): abre direto no navegador |
| `marcenaria-3d/ESQUEMA.md` | Linguagem `movel/1`: móvel descrito em JSON (mm), blocos primitivos (caixa, cilindro, tubo, puxador, esfera, grupo), macros de marcenaria e animação de portas/gavetas |
| `marcenaria-3d/pipeline/extract.py` | Extrator PyMuPDF de cotas com validação de escala (**depende do PyMuPDF/AGPL**) |
| `marcenaria-3d/blender/` | Renderizador Cycles (Blender) genérico e script para rodar todos |
| `marcenaria-3d/orcamento/` | RASCUNHO de levantamento/orçamento dos 7 modelos (o README diz que **não é confiável para compra**) |
| `insumos-marcenaria/` | Site de insumos com calculadora e leitor (preço por unidade, custo por ambiente) |
| `lista-material-marcenaria/` | App para celular (PWA com service worker) de lista de material, com testes |

## Como roda (testado em 2026-12-16)
- O build pronto `marcenaria-3d/site/index.html` foi servido por um servidor local simples e aberto num navegador (Chromium headless, renderização por software). Abre sem erro de página.
- Exemplos testados: armário da pia, home office e estante. As dimensões montadas conferem com as cotas do PDF (ex.: home office 3070 × 2450 × 640 mm; estante 2160 × 2380 × 480 mm). Portas e gavetas abrem ao clique. O visualizador avisa as premissas "que não constam no PDF" e portas que não abrem juntas.
- Envio do PDF do projeto real (19,3 MB, 34 páginas): terminou sem erro, em **cerca de 112 s** nesse ambiente (lento), com o resultado "25 peças, 384 cotas lidas do texto do PDF". É a pendência de lentidão que o próprio README já registrava.
- Para reconstruir a partir do código: `npm install` e `node build2.mjs` dentro de `marcenaria-3d/` (gera `dist/adaptativo.html`); não foi reexecutado.

## Limites
- Os modelos 3D de exemplo foram montados a partir do projeto SketchUp LayOut da cliente; as "premissas" do visualizador (o que não veio de cota ou nota) são inferências do autor, **não dados confirmados**.
- O leitor de PDF do 3D (384 cotas) é independente do leitor Python da Legna (≈ 403 cotas inteiras no mesmo PDF); **os dois não foram comparados**. Nenhuma saída do 3D é gabarito.
- O rascunho de orçamento do 3D usa premissas e **preços não confirmados**; não deve ser usado como orçamento.
- Licenças (conferir antes de qualquer uso comercial): Three.js e esbuild costumam ser MIT, pdf.js Apache-2.0; o extrator Python usa PyMuPDF (AGPL).
- O PDF original não está versionado no repositório do 3D.

## Material de referência: vídeo do visualizador (registrado em 2026-12-18)
- **Arquivo:** `WhatsApp_Video_2026-12-18_at_08.02.12.mp4`, enviado pelo responsável pelo projeto; 44,5 s, 1144 × 638, H.264 com áudio, 18,3 MB, SHA-256 `c0a4e898954d3e66d44bedbe59780910ef555b17f1f7907f8dfc920db600da27`.
- **Não está versionado** no repositório (vídeo do usuário, pode conter dados do cliente); fica com o responsável. Este registro só o descreve.
- **O que mostra (gravação de tela do visualizador 3D):** gabinete do lavabo (gavetas e portas abrindo), área de serviços (2460 × 2350 × 600 mm, 8 partes móveis, máquina de lavar, portas ripadas), home office (3070 × 2450 × 640 mm, 12 partes móveis, aviso de 8 pares que não abrem juntos) e estante (2160 × 2380 × 480 mm, sem partes móveis).
- **Comparação com o build do repositório** (`marcenaria-3d/site/index.html`, conferida em 2026-12-18): mesmo modelo e mesmas medidas, por exemplo a área de serviços com 2460 × 2350 × 600 mm, 8 partes móveis e "largura 2460 mm confere com o PDF". O painel escuro do vídeo corresponde ao tema escuro automático que o código já tem.
- **Ponto não confirmado:** no vídeo o seletor se chama "Peça"; no build testado, "Exemplo". A origem do rótulo não foi localizada no código (pode ser outro modo de uso, como depois de carregar um PDF).
- **Limites:** só as imagens foram analisadas; o áudio não foi ouvido. O vídeo não é evidência de precisão de leitura nem de validação de medidas, e continua fora do escopo da entrega da Legna.

## Regras de isolamento
1. Não importar código do 3D no `legna-marcenaria`; qualquer reaproveitamento exige aprovação e avaliação técnica e jurídica.
2. Não excluir/arquivar o repositório `Legna-scanner` nem a branch `marcenaria-3d`.
3. Recomendado (não feito): backup da branch (por exemplo, tag/branch de segurança ou cópia em outro lugar) antes de qualquer limpeza do repositório.
