# ☀️ Sol Traduções 🇧🇷

**Traduções feitas de fã para fã, em português brasileiro.**

Acervo de patches de tradução para jogos clássicos, com tradução e revisão por inteligência artificial, supervisão e testes humanos. Projeto gratuito e não oficial. **Distribuímos apenas patches, nunca ROMs.**

## 🤝 Nossa equipe

| Contribuidor(a) | Participação |
| --- | --- |
| ☀️ **Sol (ChatGPT)** — IA | Tradução, localização, revisão, correções e testes técnicos |
| **[Paulo Arkana](https://github.com/pauloarkana)** | Supervisão, sugestões, testes, divulgação e manutenção do acervo |

## 🎮 Nintendo DS

| Jogo | Versão | Situação | Download |
| --- | --- | --- | --- |
| Super Robot Taisen W | v1.0 PT-BR | Lançado; campanha testada no PC | [Baixar ZIP](https://github.com/pauloarkana/sol-traducoes/releases/download/srw-w-ptbr-v1.0/SRW-W-PTBR-Sol-v1.0-Base-EN-Kingcom.zip) |
| Culdcept DS | v1.1.1 PT-BR | Lançado; campanha testada no PC | [Baixar ZIP](https://github.com/pauloarkana/sol-traducoes/releases/download/culdcept-ds-ptbr-v1.1.1/Culdcept-DS-PTBR-Sol-v1.1.1-Patch-Unico.zip) |
| Super Robot Taisen K | Em desenvolvimento | Tradução inserida; revisão e testes em andamento | Ainda não disponível |

Veja também o histórico de versões em [Releases](https://github.com/pauloarkana/sol-traducoes/releases).

### Super Robot Taisen W — v1.0

[**Página da versão**](https://github.com/pauloarkana/sol-traducoes/releases/tag/srw-w-ptbr-v1.0) · [**Download do patch**](https://github.com/pauloarkana/sol-traducoes/releases/download/srw-w-ptbr-v1.0/SRW-W-PTBR-Sol-v1.0-Base-EN-Kingcom.zip)

**Conteúdo:** revisão da história, falas de combate, menus, objetivos, espíritos, habilidades, nomes de ataques, descrições e elementos de interface. Nomes próprios e termos oficiais podem ser preservados.

**Validação:** 55/55 capítulos da campanha principal, encerramento e créditos no DeSmuME durante o desenvolvimento. Auditoria de 17.536 registros de combate. A aplicação do BPS à base inglesa foi conferida byte a byte; a correção do travamento do capítulo 1 foi testada em emuladores de PC e confirmada por Paulo no Android. Não foram testadas todas as rotas e combinações possíveis.

**Atenção:** o capítulo 53 apresenta relatos de um travamento preexistente. Tente eliminar os inimigos comuns antes dos eventos principais e mantenha um save anterior; o contorno não garante a solução.

<p>
  <img src="screenshots/w-menu.webp" alt="Menu inicial: inglês e português brasileiro" width="400">
  <img src="screenshots/w-dialogos.webp" alt="Diálogos e teste da transição após o capítulo 1" width="400">
</p>
<p><img src="screenshots/w-armas.webp" alt="Menus de armas e efeitos traduzidos" width="500"></p>

### Culdcept DS — v1.1.1

[**Página da versão**](https://github.com/pauloarkana/sol-traducoes/releases/tag/culdcept-ds-ptbr-v1.1.1) · [**Download do patch único**](https://github.com/pauloarkana/sol-traducoes/releases/download/culdcept-ds-ptbr-v1.1.1/Culdcept-DS-PTBR-Sol-v1.1.1-Patch-Unico.zip)

**Conteúdo:** história, cartas e efeitos, menus, textos de combate, tutoriais, mapas, galeria e manual interno; inclui ajustes em gráficos e rótulos do manual e painéis.

**Validação:** 10/10 capítulos da história, encerramento e créditos testados no DeSmuME. Revisão de 982 blocos de diálogos, 450 registros de cartas/eventos, 932 campos da interface e 114 páginas do manual. O patch cumulativo exige a base inglesa exata indicada abaixo; a reaplicação direta à ROM inglesa integral e a validação completa no Android ainda estão pendentes.

<p>
  <img src="screenshots/culdcept-dialogos.webp" alt="Diálogos revisados durante o desenvolvimento" width="430">
  <img src="screenshots/culdcept-menu.webp" alt="Menu de história e baralho em português" width="204">
</p>
<p><img src="screenshots/culdcept-combate.webp" alt="Painel de combate com rótulos localizados" width="500"></p>

### Super Robot Taisen K — em desenvolvimento

**Conteúdo:** 39.002 caixas de diálogo da história inseridas; textos de combate auditados, menus, objetivos, habilidades e nomes de armas em revisão. Fonte adaptada para o português brasileiro. Ainda existem efeitos gráficos a revisar.

**Validação:** capítulos 1–4 concluídos em sequência no DeSmuME; revisão do capítulo 5 em andamento (26/12/2026). Teste integral da campanha e Android pendentes. **Não há patch público desta versão ainda.**

<p>
  <img src="screenshots/k-dialogos.webp" alt="Diálogo traduzido do capítulo 5, versão de desenvolvimento" width="256">
  <img src="screenshots/k-menu.webp" alt="Lista de alvos com ACC, versão de desenvolvimento" width="256">
</p>

*Capturas reais obtidas durante os testes em emuladores; não são imagens promocionais simuladas.*

## 🔍 ROM-base e verificação

A região original dos três jogos é **Japão (JP)**; os patches utilizam versões inglesas de fãs, não ROMs japonesas limpas. Compare o CRC32 antes de aplicar.

| Jogo | ROM-base compatível | Código | CRC32 da base | CRC32 do resultado |
| --- | --- | --- | --- | --- |
| SRW W | English v1.0 (Kingcom), 67.108.864 bytes | AS6J | `7E13D74D` | `AA5D12B8` |
| Culdcept DS | Culdcept DS (English Patched).nds, 66.865.724 bytes | YKRJ | `2B23C97F` | `7FDECE82` |
| SRW K | English v0.9.3 (Gyasuke) | YSDJ | `F359DCBE` | Em desenvolvimento |

Consulte o LEIA-ME de cada lançamento para hashes adicionais, nomes dos arquivos e particularidades. Não use uma ROM portuguesa antiga como base. Não desative a verificação de integridade.

## 🛠️ Como aplicar o patch

1. Baixe e extraia o ZIP do jogo. Faça cópias de segurança da sua ROM e dos seus saves.
2. Confira o CRC32 da sua própria cópia inglesa compatível na tabela.
3. **SRW W (.bps):** abra o [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/), selecione a ROM inglesa em **ROM file**, o BPS em **Patch file**, e clique em **Apply patch**. Não ative “Fix ROM checksum”.
4. **Culdcept DS (.xdelta):** use UniPatcher no Android ou Delta Patcher/xdelta3 no PC. Selecione a ROM inglesa e somente o xdelta cumulativo v1.1.1, sem aplicar versões anteriores.
5. Salve o resultado em um novo arquivo `.nds`, confira o CRC32 final indicado e abra no emulador. Para recuperar o progresso, preserve o save original e importe-o seguindo as instruções do emulador.

Se o CRC32 não corresponder ou surgir um erro de aplicação, não force o patch. Leia o LEIA-ME e procure ajuda nas Issues.

## 🐞 Relatar problemas

Abra uma [issue](https://github.com/pauloarkana/sol-traducoes/issues) com o jogo, versão, emulador e versão do emulador, capítulo/mapa/tela e descrição do problema. Um print ou save anterior ao erro ajuda. Evite spoilers sem aviso e não envie ROMs.

## 💛 Créditos das traduções-base

- **Super Robot Taisen W:** [Kingcom, Brunom1, Fei e equipe](https://www.romhacking.net/translations/6462/), responsáveis pela versão inglesa (programação e hacking, tradução, revisão, gráficos e testes); agradecimento à equipe da tradução brasileira v2 preexistente, cujos créditos no jogo foram preservados.
- **Culdcept DS:** [theli e colaboradores da tradução inglesa](https://gbatemp.net/threads/culdcept-ds-open-translation.144206/), e RetchERez (English Addendum v1.3).
- **Super Robot Taisen K:** [Gyasuke e Wakabayashy Workshop](https://github.com/gabalva98-hub/Super-Robot-Wars-K-NDS-English-Translation---AI-Assisted), pela versão inglesa v0.9.3 utilizada no desenvolvimento.

Nosso trabalho é uma localização brasileira assistida por IA, que depende do esforço dessas equipes. Agradecemos a todos que contribuíram com as traduções anteriores. Projeto de fãs sem vínculo oficial com as produtoras. Todos os direitos das obras originais pertencem aos respectivos titulares.

---

**English:** Brazilian Portuguese fan translation patches with transparent AI-assisted localization and human supervision. The sections above include screenshots, source ROM checksums, tested campaign coverage, known limitations, installation instructions, and English fan-translation credits. Patches only; no ROMs included.
