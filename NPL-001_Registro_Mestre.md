# NPL-001 | Network Privacy & Anonymity Lab

**Enrique Jamir da Silva** · Graduando em Defesa Cibernética · Blue Team · Em desenvolvimento · Revisão de 17/12/2026

# Introdução:

Em um dos meus estudos diários no vasto mundo da CiberSegurança, eis que me deparo com um tópico que me despertou a seguinte dúvida: "como posso verificar se uma política de proteção continua protegendo o sistema mesmo depois de 1. reiniciar a máquina e/ou 2. desconectar e reconectar uma interface de acesso remoto à internet (placa externa de internet)?

Pois, o desenvolvimento do NPL-001 veio para me ajudar a tirar essa dúvida em específico. Mas também, por se tratar de um projeto em desenvolvimento constante, ele não investiga somente essa pergunta, como também serve/serviu como resposta para outras dúvidas que tive durante todo o processo. Espero que este projeto sirva de aprendizado para outras pessoas assim como serivu e tem servido de tanto aprendizado para mim!

Desenvolvido e testado em uma VM rodando Kali Linux - distribuição GNU/Linux baseada no Debian -, com documentação de (muitos) erros e tentativas, com testes de persistência, com captura de tráfego e auditoria das evidências encontradas.

# 1. Resultados documentados:

| Teste          | Resultado                   | Alcance                                                                                  |
| -------------- | --------------------------- | ---------------------------------------------------------------------------------------- |
| Kernel e rede  | **28/28**                   | 3 parâmetros de kernel e 25 parâmetros de rede conferidos após reinicialização           |
| Reconexão USB  | **5/5**                     | Parâmetros reaplicados na interface recriada; com NAT preservado                         |
| AA-PERSIST-001 | **12/12**                   | Perfil do tcpdump carregado automaticamente em Enforce no reboot observado               |
| OBS-036        | **6/6 arquivos conferidos** | Três manifestos falharam na rotina inicial. O teste a partir da raiz confirmou os hashes |

## Observações: Os resultados vêm dos registros de 6 e 7 de dezembro de 2026. Cada linha mede um conjunto próprio. Obviamente, a validação de anonimato é algo que ainda não consegui comprovar efetivamente por uma série de fatores que incluem dentre eles a falta de conhecimento à epoca em que escrevo isto.

## Arquitetura experimentada:

```mermaid
flowchart TD
  W[Windows 11] --> V[VirtualBox]
  V --> K[Kali Linux]
  V --> N[NAT]
  K --> E[eth0]
  E --> N
  U[D-Link DWA125] --> P[USB passthrough]
  P --> R[rt2800usb]
  R --> F[wlan0 sem associação no teste]
  K --> S[systemd]
  S --> A[npl-apparmor.service]
  A --> T[Perfil do tcpdump em Enforce]
```

## Caso em destaque: Obersevação nº 36 (OBS-036)

Uma auditoria marcou três manifestos como reprovados. O verificador entrava na pasta de cada manifesto antes de resolver os caminhos. Para uma referência que já começava com `docs/`, isso gerava `docs/docs/`. A conferência a partir da raiz encontrou os seis arquivos e confirmou seus hashes. Essa distinção orientou a correção do verificador e evitou classificar o evento como adulteração sem evidência.

## Documentação:

- [Inventário e 28 parâmetros](#cap1)
- [Casos técnicos e decisões](#cap2)
- [Fontes, extratos e integridade](#cap3)

**Ferramentas Utilizadas** · Virtual Machine - VirtualBox, Sistema Operacional - Kali Linux, sysctl, nftables, AppArmor, systemd, tcpdump e SHA-256.

Este repositório documental estará em constante desenvolvimento.

## Utilização de IA:

A organização e redação deste presente documento ocorreu com uso e apoio do ChatGPT, especificamente o modelo GPT-6.2 Sol no dia 17 de Dezembro de 2026.

---

<a id="cap1"></a>

# 01 · Inventário técnico:

| Camada             | Componente                               | Estado no recorte                                                          |
| ------------------ | ---------------------------------------- | -------------------------------------------------------------------------- |
| Hospedeiro         | Windows 11 e VirtualBox(KALI)            | VM operacional. Isolamento entre sistemas em revisão                       |
| Rede virtual       | eth0 via NAT e lo local                  | IPv4 externo funcional. IPv6 externo sem rota no teste                     |
| Rede física        | D-Link DWA-125 via USB, rt2800usb, wlan0 | Reconexão validada sem associação ao ponto de acesso                       |
| Filtragem          | nftables                                 | Ativo. Políticas relatadas de entrada e encaminhamento DROP e saída ACCEPT |
| Controle de acesso | AppArmor e systemd                       | Perfil seletivo do tcpdump em Enforce                                      |
| Evidências         | PCAP, registros e manifestos SHA-256     | Cinco capturas descritas em E02. Binários originais fora do pacote         |

## Valores observados em E01 · linhas 105–137:

Cada linha corresponde a uma comparação registrada. Os escopos all, default e as três interfaces explicam por que cinco parâmetros de rede produziram 25 verificações. A tabela reproduz o estado daquela VM.

|  Nº | Chave sysctl                             | Valor | Resultado |
| --: | ---------------------------------------- | ----: | --------- |
|   1 | `kernel.kptr_restrict`                   |     2 | PASS      |
|   2 | `kernel.dmesg_restrict`                  |     1 | PASS      |
|   3 | `kernel.yama.ptrace_scope`               |     1 | PASS      |
|   4 | `net.ipv4.conf.all.accept_redirects`     |     0 | PASS      |
|   5 | `net.ipv4.conf.default.accept_redirects` |     0 | PASS      |
|   6 | `net.ipv4.conf.eth0.accept_redirects`    |     0 | PASS      |
|   7 | `net.ipv4.conf.lo.accept_redirects`      |     0 | PASS      |
|   8 | `net.ipv4.conf.wlan0.accept_redirects`   |     0 | PASS      |
|   9 | `net.ipv4.conf.all.send_redirects`       |     0 | PASS      |
|  10 | `net.ipv4.conf.default.send_redirects`   |     0 | PASS      |
|  11 | `net.ipv4.conf.eth0.send_redirects`      |     0 | PASS      |
|  12 | `net.ipv4.conf.lo.send_redirects`        |     0 | PASS      |
|  13 | `net.ipv4.conf.wlan0.send_redirects`     |     0 | PASS      |
|  14 | `net.ipv4.conf.all.rp_filter`            |     2 | PASS      |
|  15 | `net.ipv4.conf.default.rp_filter`        |     2 | PASS      |
|  16 | `net.ipv4.conf.eth0.rp_filter`           |     2 | PASS      |
|  17 | `net.ipv4.conf.lo.rp_filter`             |     2 | PASS      |
|  18 | `net.ipv4.conf.wlan0.rp_filter`          |     2 | PASS      |
|  19 | `net.ipv4.conf.all.log_martians`         |     1 | PASS      |
|  20 | `net.ipv4.conf.default.log_martians`     |     1 | PASS      |
|  21 | `net.ipv4.conf.eth0.log_martians`        |     1 | PASS      |
|  22 | `net.ipv4.conf.lo.log_martians`          |     1 | PASS      |
|  23 | `net.ipv4.conf.wlan0.log_martians`       |     1 | PASS      |
|  24 | `net.ipv6.conf.all.accept_redirects`     |     0 | PASS      |
|  25 | `net.ipv6.conf.default.accept_redirects` |     0 | PASS      |
|  26 | `net.ipv6.conf.eth0.accept_redirects`    |     0 | PASS      |
|  27 | `net.ipv6.conf.lo.accept_redirects`      |     0 | PASS      |
|  28 | `net.ipv6.conf.wlan0.accept_redirects`   |     0 | PASS      |

## Decisões registradas:

O projeto separou os arquivos de kernel e rede e preservou os valores anteriores para reversão seletiva. A equipe de teste manteve IPv6 habilitado durante a investigação da falta de rota e escolheu rp_filter em modo flexível para acomodar múltiplas interfaces. Nenhuma reversão emergencial foi necessária no ensaio.

---

<a id="cap2"></a>

# 02 · Casos técnicos:

## NPL-01 · Persistência e regressão de rede:

**Pergunta:** "Os controles setados sobrevivem à inicialização sem interromper o uso normal da VM?"

Em 06/12, o registro compara os valores ativos com os esperados e documenta um reboot controlado.
Os 28 valores coincidiram.
O Loopback, os gateways e a resolução de nomes passaram nos testes registrados.
A requisição HTTPS por IPv4 retornou HTTP 200.
O firewall permaneceu ativo.
[E01, linhas 547–582 e 616–620]

**Exceção OBS-008:**
A VM alcançava o gateway IPv6 e resolvia nomes.
Ao tentar alcançar um destino externo, recebeu 'ICMPv6 Destination Unreachable, No Route'.
O Windows estava sem rota padrão IPv6 (!).
O diagnóstico localiza uma limitação de roteamento.
A causa ficou aberta.
Não há evidência suficiente para atribuí-la ao provedor ou ao hardening (à época que registro esse Registro Mestre, suspeito que o problema para a rota do IPv6 está no Windows, mas carece de INVESTIGAÇÃO).

## NPL-02 · Reconexão do adaptador:

A remoção física e a reconexão do adaptador recriaram wlan0.
O teste conferiu cinco valores de rede sem reaplicar sysctl manualmente.
Todos passaram e a conexão via NAT continuou disponível.
[E01, linhas 622–632]

**Limite.** A interface permaneceu desconectada do ponto de acesso. O teste mede a configuração da interface recriada. A conectividade externa observada pela VM seguia pelo NAT.

## NPL-03 · AppArmor e menor privilégio

O primeiro experimento, AA-TEST-001, revelou uma interpretação incorreta dos curingas do perfil. No AA-TEST-002, um shell sem confinamento conseguiu ler dois PCAP equivalentes. O tcpdump confinado teve a leitura do arquivo oculto protegido negada. A auditoria do kernel corroborou a negação. A comparação entre os processos permitiu distinguir uma restrição de política de um arquivo simplesmente ilegível. [E02, linhas 323–337]

AA-NET-001 confirmou a regressão de rede. No AA-PERSIST-001, o serviço dedicado carregou o perfil em Enforce e a captura continuou funcional após reiniciar. Os 12 critérios passaram. O serviço nativo do AppArmor estava desabilitado. O resultado cobre o perfil selecionado e um reboot observado. [E02, linhas 338–377 e 446–459]

**Decisão OBS-034.** O histórico registra negações de CAP_SYS_ADMIN e CAP_DAC_READ_SEARCH. Como as funções avaliadas permaneceram operacionais, a decisão foi manter as restrições. Em nova versão do pacote, repetir tanto a operação permitida quanto a negada.

## NPL-04 · Triagem de falha de integridade

Em 07/12, o verificador terminou com código 1. Dos 63 manifestos, 60 passaram e 3 falharam. Seis referências não foram resolvidas. [E02, linhas 55–139]

| Hipótese                  | Contraprova                                           | Conclusão                             |
| ------------------------- | ----------------------------------------------------- | ------------------------------------- |
| Arquivos ausentes         | Os seis foram localizados a partir da raiz            | Descartada para a amostra             |
| Conteúdo divergente       | As três verificações estritas retornaram código 0     | Nenhuma divergência nos seis arquivos |
| Base de caminho incorreta | A rotina duplicava docs/ em caminhos relativos à raiz | Causa confirmada                      |

**Tratamento.** Preservar a primeira falha junto da contraprova. Registrar a convenção de caminhos de cada manifesto e testar as duas bases. A contraprova confirmou a causa. O aceite da versão corrigida exige o relatório da nova execução.

## Atualização posterior · 17/12

O histórico relata revisão inicial do Windows, atualização do VirtualBox e ativação de registros do firewall. Classificação documental de execução relatada. A revisão do isolamento host/guest requer evidência própria.

---

<a id="cap3"></a>

# 03 · Registro de evidências

As referências de linha usam os arquivos de texto recebidos, contando a primeira linha como 1. Os hashes abaixo foram calculados sobre os dois registros integrais durante esta revisão. Servem para identificar as cópias consultadas.

| ID  | Arquivo consultado            | SHA-256                                                            |
| --- | ----------------------------- | ------------------------------------------------------------------ |
| E01 | E01.txt | `be37138589ceddfc6e768fbbc66b1ca81e2fda795067d9df3fb5b14fecca6952` |
| E02 | registro(20261207-171726).txt | `ed39f7e2e30b1c65be23b98c01268bad15a120929bdc476e2b2577465590d2d9` |

## Extratos selecionados

Trechos dos registros, com omissão das demais linhas. Os documentos originais incluem relatórios redigidos no laboratório do terminal do KALI.

### E01 · linhas 547–554

```text
## 3. Deployment Results

- Network parameters validated: 25/25.
- Combined kernel and network parameters validated: 28/28.
- Configuration validation failures: 0.
- Deployment exit status: 0.
- Evidence integrity: 10/10 reports verified.
- Emergency rollback: Not required.
```

### E01 · linhas 616–632

```text
## Persistence Validation

The persistent network configuration was successfully installed and validated after a controlled system reboot.

All 28 combined kernel and network security parameters matched their expected values.

## USB Hotplug Validation

Physical removal and reconnection of the external wireless adapter resulted in successful interface recreation.

All five selected wireless network security parameters were automatically available without manual sysctl reapplication.

- Passed: 5
- Failed: 0
- NAT connectivity: Preserved
- Firewall: Active
- Wireless association: Disconnected
```

### E02 · linhas 119–138

```text
All six affected files were confirmed to exist.

The three affected manifests were independently verified from the project root using strict SHA-256 verification.

Results:

| Artifact                                 | Result |
|------------------------------------------|--------|
| docs/tests/AA-TEST-001.md                | PASS   |
| docs/tests/AA-TEST-002.md                | PASS   |
| docs/findings/OBS-035.md                 | PASS   |
| docs/tests/AA-NET-001.md                 | PASS   |
| evidence/apparmor-network-test-start.txt | PASS   |
| evidence/AA-NET-001-kernel-audit.txt     | PASS   |

All three verification commands returned exit status 0.

No hash mismatch was observed among the six affected files.

The path resolution defect was experimentally confirmed.
```

### E02 · linhas 323–336

```text
## 6. Functional Security Experiments

| Experiment     | Objective                                     | Result                        |
|----------------|-----------------------------------------------|-------------------------------|
| AA-TEST-001    | Initial path-based access control test        | Unexpected outcome — resolved |
| AA-TEST-002    | Corrected mandatory access control test       | PASSED                        |
| AA-NET-001     | Network regression validation                 | PASSED                        |
| AA-PERSIST-001 | Policy persistence and post-reboot validation | PASSED — 12/12                |

The initial path-based experiment identified an incorrect assumption concerning AppArmor wildcard matching.

The corrected experiment demonstrated that an unconfined shell could read two equivalent PCAP files while the confined tcpdump process was denied access to the protected hidden file.

The denial was independently corroborated by kernel audit records.
```

### E02 · linhas 366–376

```text
## 8. Packet Capture Evidence

| Capture                    | Experimental purpose              |
|----------------------------|-----------------------------------|
| apparmor-baseline.pcap     | Unconfined functional baseline    |
| apparmor-complain.pcap     | Complain-mode validation          |
| apparmor-enforce.pcap      | Enforce-mode validation           |
| apparmor-eth0-enforce.pcap | Network interface regression      |
| apparmor-post-reboot.pcap  | Post-reboot functional validation |

All five captures passed SHA-256 integrity verification.
```

## Posteriores

O resumo histórico de 75/75 testes do RC2 e 81/81 manifestos com 138 referências.
E02 documenta a falha anterior e a contraprova.

---

<a id="cap4"></a>

# 04 · Matriz de competências para SOC N1

| Competência                | Evidência           | Como explicar em entrevista                                                                                                 |
| -------------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Triagem de eventos         | OBS-036, E02        | Reproduzi a falha de caminho e conferi os arquivos antes de atribuir o alerta a alteração de conteúdo.                      |
| Análise de rede            | OBS-008, E01        | Separei resolução de nomes, alcance do gateway e rota externa para localizar o problema de IPv6.                            |
| Linux e gestão de mudanças | NPL-01, E01         | Comparei os valores após reiniciar e verifiquei se a conectividade foi preservada.                                          |
| Controle de acesso         | AA-TEST-002, E02    | Comparei a leitura dos arquivos por processos com políticas diferentes e correlacionei a negação com a auditoria do kernel. |
| Continuidade do controle   | AA-PERSIST-001, E02 | Verifiquei o carregamento do perfil e a operação real do tcpdump depois da inicialização.                                   |
| Documentação               | E01 e E02           | Registrei resultados, exceções e limites de cada teste.                                                                     |

---

<a id="cap5"></a>

# 05 · Pendências e aceite

Para a próxima revisão.

| Prioridade | Entrega                        | Critério de aceite                                                                               | Evidência                                               |
| ---------- | ------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------- |
| P0         | Encerramento da OBS-036        | Verificador aceita bases válidas; arquivo ausente; hash divergente                               | Versão; resultado testes, inventário e códigos de saída |
| P0         | Isolamento host/guest, OBS-033 | Pastas, clipboard, arrastar/soltar e USB. Comportamento observado com a política pretendida      | Configuração e testes                                   |
| P1         | Revisão do Windows             | Vincular versão do VirtualBox, estado do firewall e registro de eventos ao inventário da VM      | Relatório com data e versão                             |
| P1         | Regressão AppArmor             | Repetir captura permitida e leitura negada após atualização e novo reboot                        | Logs do serviço, auditoria e hashes dos PCAP            |
| P1         | IPv6 e associação Wi-Fi        | Documentar separadamente gateway, rota externa e tráfego por interface em rede própria           | Matriz por interface e família IP                       |
| P2         | Privacidade de saída           | Definir caminhos permitidos e comparar DNS, IPv4 e IPv6 em operação normal e em falha controlada | Matriz esperado/observado e extratos sanitizados        |

## Regra de fechamento

Registro de data, ambiente, resultado esperado, resultado observado, evidência, exceções e responsável.
Manter a falha original junto do reteste.
Uma mudança de versão inicia uma nova rodada de validação.

---

| Data       | Versão     | Alteração        | Autor                  |
| ---------- | ---------- | ---------------- | ---------------------- |
| 2026-02-17 | NPL-0010.1 | Registro inicial | Enrique Jamir da Silva |
