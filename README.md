# DesafioRansomwareKeylogger — Repositório Educacional (Segurança)

Aviso importante
- Este repositório contém artefatos identificados como maliciosos (ransomware, keylogger). NÃO execute esses arquivos em sistemas de produção ou máquinas conectadas à Internet.
- Use apenas em ambiente de laboratório isolado, com snapshots e autorização explícita. Este README foca em estudo, detecção e mitigação, não em criação de malware.

Objetivo
- Fornecer material para estudo e exercícios de defesa: identificação de indicadores, procedimentos de contenção, regras de detecção e simuladores seguros que modelam comportamento sem causar dano.

Estrutura do repositório (resumida)
- 03__Códigos/
  - MALWARE/ — artefatos reais / perigosos (manter offline e somente para análise autorizada)
  - Keylogger/ — scripts de captura/exfiltração e logs (não executar)
- my-project/ — scaffold TypeScript (ex.: entregáveis do exercício)
- docs/ — relatórios e instruções (inclui relatorio.md)
- detection/ — regras YARA e notas de monitoramento (educacional)
- simulations/ — simuladores seguros (recomendado substituir execuções perigosas por estes)
- lab/ — checklist e instruções de laboratório

Uso seguro (passos mínimos)
1. Preparar VMs isoladas: criar pelo menos uma VM alvo e uma VM de analista, ambas em rede isolada (host-only / internal).  
2. Criar snapshots antes de qualquer atividade.  
3. Não conectar VMs à Internet pública.  
4. Tratar os conteúdos de MALWARE/ e Keylogger/ como evidência: copiar para mídia de análise e preservar hashes; NÃO executar em hosts não isolados.  
5. Para exercícios práticos, usar apenas os scripts em simulations/ (simuladores seguros) e as regras em detection/.

Itens perigosos (não executar)
- 03__Códigos/MALWARE/ransoware.py  
- 03__Códigos/MALWARE/chave.key  
- 03__Códigos/Keylogger/keylogger*.py*  
- Qualquer script que capture teclas ou criptografe arquivos sem autorização

Simulações seguras recomendadas
- simulations/ransomware_simulator.py — cria cópias marcadas de arquivos e gera nota educativa (NÃO criptografa nem altera originais).  
- simulations/keylogger_simulator.py — lê de `simulated_input.txt` e grava logs simulados (NÃO captura teclado real).  
- Use estas simulações para validar regras YARA, IDS e procedimentos de resposta.

Detecção e resposta (breve)
- Monitorar criação massiva/renomeação de arquivos, extensões suspeitas (.locked), presença de notas de resgate e processos Python invocando bibliotecas de criptografia ou pynput.  
- Exemplo de ação: isolar host, criar imagem forense (dd), coletar logs, restaurar backup/snapshot, trocar credenciais comprometidas e realizar análise forense.

Entrega / Relatórios
- Incluir: docs/relatorio.md (análise), detection/yara_rules_example.yar, lab/snapshots_checklist.md, simulations/ (scripts seguros) e evidências (prints / hashes) obtidas em VMs isoladas.

Conformidade e ética
- Execute testes apenas com autorização escrita. Siga políticas de privacidade, incident response e leis aplicáveis.

Contato
- Perguntas técnicas: incluir em ISSUE no repositório (não anexar arquivos executáveis).
```// filepath: README.md
# DesafioRansomwareKeylogger — Repositório Educacional (Segurança)

Aviso importante
- Este repositório contém artefatos identificados como maliciosos (ransomware, keylogger). NÃO execute esses arquivos em sistemas de produção ou máquinas conectadas à Internet.
- Use apenas em ambiente de laboratório isolado, com snapshots e autorização explícita. Este README foca em estudo, detecção e mitigação, não em criação de malware.

Objetivo
- Fornecer material para estudo e exercícios de defesa: identificação de indicadores, procedimentos de contenção, regras de detecção e simuladores seguros que modelam comportamento sem causar dano.

Estrutura do repositório (resumida)
- 03__Códigos/
  - MALWARE/ — artefatos reais / perigosos (manter offline e somente para análise autorizada)
  - Keylogger/ — scripts de captura/exfiltração e logs (não executar)
- my-project/ — scaffold TypeScript (ex.: entregáveis do exercício)
- docs/ — relatórios e instruções (inclui relatorio.md)
- detection/ — regras YARA e notas de monitoramento (educacional)
- simulations/ — simuladores seguros (recomendado substituir execuções perigosas por estes)
- lab/ — checklist e instruções de laboratório

Uso seguro (passos mínimos)
1. Preparar VMs isoladas: criar pelo menos uma VM alvo e uma VM de analista, ambas em rede isolada (host-only / internal).  
2. Criar snapshots antes de qualquer atividade.  
3. Não conectar VMs à Internet pública.  
4. Tratar os conteúdos de MALWARE/ e Keylogger/ como evidência: copiar para mídia de análise e preservar hashes; NÃO executar em hosts não isolados.  
5. Para exercícios práticos, usar apenas os scripts em simulations/ (simuladores seguros) e as regras em detection/.

Itens perigosos (não executar)
- 03__Códigos/MALWARE/ransoware.py  
- 03__Códigos/MALWARE/chave.key  
- 03__Códigos/Keylogger/keylogger*.py*  
- Qualquer script que capture teclas ou criptografe arquivos sem autorização

Simulações seguras recomendadas
- simulations/ransomware_simulator.py — cria cópias marcadas de arquivos e gera nota educativa (NÃO criptografa nem altera originais).  
- simulations/keylogger_simulator.py — lê de `simulated_input.txt` e grava logs simulados (NÃO captura teclado real).  
- Use estas simulações para validar regras YARA, IDS e procedimentos de resposta.

Detecção e resposta (breve)
- Monitorar criação massiva/renomeação de arquivos, extensões suspeitas (.locked), presença de notas de resgate e processos Python invocando bibliotecas de criptografia ou pynput.  
- Exemplo de ação: isolar host, criar imagem forense (dd), coletar logs, restaurar backup/snapshot, trocar credenciais comprometidas e realizar análise forense.

Entrega / Relatórios
- Incluir: docs/relatorio.md (análise), detection/yara_rules_example.yar, lab/snapshots_checklist.md, simulations/ (scripts seguros) e evidências (prints / hashes) obtidas em VMs isoladas.

Conformidade e ética
- Execute testes apenas com autorização escrita. Siga políticas de privacidade, incident response e leis aplicáveis.

Contato
- Perguntas técnicas: incluir em ISSUE no repositório (não anexar arquivos executáveis).