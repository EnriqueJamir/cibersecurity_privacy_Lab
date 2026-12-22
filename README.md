# NPL-001 — Network Privacy & Anonymity Lab

**Projeto pessoal de estudos em cibersegurança | Em desenvolvimento**

## Como surgiu o projeto?

Durante meus estudos em Defesa Cibernética, surgiu uma dúvida: como posso saber se uma configuração de segurança continua funcionando depois que reinicio o computador ou desconecto e reconecto um adaptador de rede?

Foi a partir dessa pergunta que nasceu o NPL-001. Inicialmente, queria compreender melhor a privacidade nas redes, mas percebi que, antes de estudar mecanismos de anonimato, precisava conhecer melhor o próprio sistema pelo qual minhas informações trafegam.

## O que me motivou a realizar os testes?

### Preparação do ambiente

Escolhi utilizar o Kali Linux em uma máquina virtual no Windows 11 para ter um ambiente dedicado aos estudos. Queria poder experimentar configurações sem precisar alterar diretamente meu sistema principal.&#x20;

As compreensões dos limites dessa virtualização ainda estão sendo compreendidas.

### Proteção do sistema e da rede

Comecei a estudar configurações do kernel e da rede utilizando o `sysctl` e `nftables`. Minha intenção era entender como reduzir exposições sem impedir o funcionamento normal do sistema.

De que adianta configurar uma proteção se ela deixa de funcionar quando o computador é reiniciado?&#x20;

Por isso, comparei as configurações antes e depois da reinicialização. Também desconectei e reconectei meu adaptador Wi-Fi (pra isso usei uma placa externa antiga que possuía - DWA-125 D-Link) para observar se as configurações permaneciam presentes na interface recriada.

### Limitação das permissões de uma aplicação

Ao estudar o AppArmor, surgiu outra questão: uma aplicação precisa ter acesso a todos os recursos do computador para realizar sua função?

Utilizei o `tcpdump`, uma ferramenta de captura de tráfego, para experimentar essa ideia. Procurei entender se seria possível restringir o acesso da aplicação a determinados arquivos sem impedir sua função principal.

O primeiro teste revelou uma interpretação incorreta das regras. Após revisar a configuração, consegui observar uma operação negada e manter a captura funcional. Também testei o carregamento automático da proteção após reiniciar o sistema.

Esse exercício me ajudou a compreender o “princípio do menor privilégio”: conceder apenas as permissões necessárias, em vez de liberar acessos por conveniência, ao léu.

### Verificação das evidências

Passei a utilizar SHA-256 para conferir a integridade dos arquivos gerados durante os experimentos. Afinal, como confiar em um resultado se não consigo verificar se o registro utilizado como referência permaneceu inalterado?

Durante uma dessas verificações, três manifestos apresentaram falhas. Uma nova conferência mostrou que os seis arquivos envolvidos existiam e que seus hashes correspondiam aos valores esperados. O problema estava na forma como o verificador procurava os arquivos (quem diria, né?).

Esse episódio me ensinou que um alerta NÃO é necessariamente a confirmação de um problema de segurança. É preciso investigar antes de concluir.

## Ambiente e ferramentas

| Recurso | Por que utilizei |
| - | - |
| Windows 11 e VirtualBox | Criar e executar o ambiente de estudos. Estudar sobre Virtualização. |
| Kali Linux | Estudar redes e segurança de sistemas |
| D-Link DWA-125 | Experimentar a reconexão de uma interface Wi-Fi - e por que era uma interface que podia ligar/desligar facilmente por ser externa e, principalmente, porque esse equipamento estava sem serventia e eu queria dar uma nova função para ele.&#x20; |
| sysctl | Estudar consultas e ajustes de configurações do kernel e da rede |
| nftables | Estudar a filtragem de tráfego |
| AppArmor | Estudar a experimentação de restrições de acesso de aplicações |
| systemd | Estudar o teste de carregamento automático de configurações |
| tcpdump | Estudar a captura e observar o tráfego de rede |
| SHA-256 | Estudar sobre conferência a integridade de arquivos |

## O que consegui verificar até agora?

Os resultados abaixo correspondem aos experimentos documentados.

| Experimento | Resultado observado |
| - | - |
| Reinicialização do sistema | 28 de 28 configurações conferidas |
| Reconexão do adaptador USB | 5 de 5 configurações conferidas |
| Persistência do perfil AppArmor | 12 de 12 critérios atendidos |
| Investigação da OBS-036 | 6 de 6 arquivos conferidos sem divergência de hash |

Esses resultados se limitam às condições dos testes realizados. A conexão externa durante o teste de reconexão continuou utilizando NAT, pois o adaptador Wi-Fi não estava associado a um ponto de acesso. Também encontrei uma dificuldade de roteamento IPv6 cuja causa ainda não consegui confirmar.

## O que ainda quero aprender?

- Compreender melhor o isolamento entre a máquina virtual e o Windows.

- Investigar a conectividade IPv6 e testar a comunicação pelo adaptador Wi-Fi.

- Aprofundar meus estudos sobre Tor, SOCKS5 e privacidade nas redes.

- Investigar possíveis vazamentos de IP e DNS e estudar DNS criptografado.

- Melhorar a automação das verificações e repetir os testes após alterações no ambiente.

Ainda não consegui comprovar o anonimato do ambiente. O nome do projeto representa o que pretendo estudar, e não uma garantia de proteção já alcançada!\
\
Novamente, este projeto é um projeto que estará continuamente em desenvolvimento e, essencialmente, não terá um fim.

## Documentação e aprendizado

O Registro Mestre do NPL-001 reúne os detalhes técnicos, os resultados, as falhas, as evidências e as pendências do laboratório. Optei por manter o README mais simples, apresentando principalmente as motivações por trás dos experimentos.

Os estudos são realizados em ambientes controlados. Credenciais, informações privadas e capturas sensíveis não serão publicadas.

## AVISO IMPORTANTE QUANTO AO USO DE INTELIGÊNCIA ARTIFICIAL!

Utilizo ChatGPT versão gratuita, à época de Dez de 2026, como apoio ao aprendizado, à compreensão dos conceitos, à elaboração de procedimentos e à organização da documentação.&#x20;

Isso não significa que eu domine todas as tecnologias utilizadas ou que tenha desenvolvido todas as soluções de forma independente.

Meu objetivo principal é compreender progressivamente o que estou executando, pois percebo que no atual momento do meu curso de graduação não consigo ter acesso às informações necessárias para alguns projetos que gostaria de desenvolver. Além do uso de I.A, também faço uso de tecnologias e metodologias criadas por outras fontes como cursos à parte/ videoaulas de plataformas gratuitas ou pagas e informações de livros. Entendo também que o uso de I.A. serve como base para alguns assuntos mas é preciso sim questionar as orientações recebidas e, com método, confrontá-las com os resultados dos testes.&#x20;

## Sobre mim

Sou **Enrique Jamir da Silva**, graduando em Defesa Cibernética, com interesse em segurança de redes, Linux e segurança defensiva (Blue Team).

Este projeto não pretende demonstrar que já sei tudo sobre cibersegurança. Pelo contrário, ele existe justamente porque ainda tenho muito a aprender. Espero que o registro das minhas dúvidas, tentativas e descobertas também possa ajudar outros estudantes.

[GitHub](https://github.com/EnriqueJamir) | [LinkedIn](https://www.linkedin.com/in/enriquejamir/)

Licença pretendida: MIT.
