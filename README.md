# Auditoria de autenticação com Kali Linux e Medusa

Projeto de aprendizagem desenvolvido para o desafio **Criando um Ataque Brute Force de senhas com Medusa e Kali Linux**, da DIO.

## 1. Objetivo

Estudar os riscos associados a senhas fracas, reutilização de credenciais e ausência de controles de autenticação nos serviços FTP, Web e SMB. O foco prático deste trabalho foi o DVWA, com registro das dificuldades encontradas e reflexão sobre medidas de prevenção.

## 2. Ambiente de laboratório

| Componente | Finalidade |
|---|---|
| Bazzite Linux | Sistema hospedeiro |
| Virt-Manager / QEMU/KVM | Virtualização, em substituição ao VirtualBox |
| Kali Linux | Ambiente de estudo de segurança |
| Metasploitable 2 | Máquina vulnerável de laboratório |
| DVWA | Aplicação web deliberadamente vulnerável |
| Medusa | Ferramenta de auditoria de autenticação estudada |
| Ferramentas do navegador | Observação de respostas HTTP |

O laboratório foi adaptado ao Bazzite com QEMU/KVM e rede isolada do libvirt, em substituição ao VirtualBox. Inicialmente o Kali foi utilizado via Distroshelf/Distrobox; posteriormente foi instalada uma VM Kali. O XML confirma a ausência de encaminhamento na rede do libvirt; a ausência de rotas externas adicionais não foi testada. Consulte a [jornada de configuração](docs/laboratorio.md).

## 3. Conceitos estudados

O reconhecimento inicial no laboratório registrou 1.000 portas TCP analisadas, 23 abertas e 977 fechadas, em 0,56 s. O resultado indica exposição de serviços, não comprovação de vulnerabilidades. A identificação de versões não foi confirmada.

- **Força bruta:** tentativas repetidas de autenticação para descobrir uma senha.
- **Ataque de dicionário:** uso de um conjunto de senhas candidatas, denominado wordlist.
- **Password spraying:** tentativa de uma mesma senha em múltiplas contas, em contraste com várias senhas para uma única conta.
- **Enumeração:** identificação de informações sobre serviços ou contas; não equivale à comprovação de acesso.
- **Falso positivo:** indicação de sucesso que não corresponde a uma autenticação efetivamente aceita.

## 4. Cenário FTP — estudo conceitual

O FTP tradicional não protege adequadamente credenciais em trânsito. Senhas previsíveis e falta de limitação de tentativas aumentam o risco de acesso indevido. O cenário proposto pela DIO permite estudar a importância de autenticação robusta e de protocolos protegidos.

**Resultado:** estudo documentado; execução e acesso bem-sucedido não confirmados pelas evidências revisadas.

**Mitigação:** substituir FTP por SFTP quando possível, desativar serviços desnecessários, restringir acesso por rede e monitorar falhas de autenticação.

## 5. Cenário Web — DVWA

### 5.1 Observação do ambiente

Foi registrada a interface de login do DVWA no ambiente virtualizado. Também foram coletadas capturas da área Brute Force, do código apresentado pela aplicação e dos registros HTTP.

![Interface de login do DVWA, recorte da captura original](images/01-dvwa-login.png)

### 5.2 Testes de autenticação

A atividade prática envolveu a observação das respostas da aplicação e o estudo da automação de tentativas com Medusa. Os registros de terminal e navegador foram preservados para revisão privada.

### 5.3 Dificuldade encontrada: falso sucesso

Durante os testes, a ferramenta apresentou indicações de sucesso cuja validade não foi confirmada. Uma resposta HTTP ou uma mensagem de sucesso da ferramenta, isoladamente, não comprova que uma sessão autenticada foi estabelecida.

A causa do comportamento permanece indeterminada. Por isso, o resultado foi classificado como inconclusivo, sem alegação de descoberta de credenciais ou acesso indevido confirmado.

**Mitigação:** limitação de tentativas, autenticação multifator quando aplicável, armazenamento seguro de senhas, gestão de sessões e monitoramento de eventos de autenticação.

## 6. Cenário SMB — estudo conceitual

O password spraying explora a possibilidade de uma senha previsível ser compartilhada entre diferentes contas. A exposição de informações sobre usuários pode ampliar o risco, mas a identificação de uma conta não comprova que ela possa ser acessada.

**Resultado:** estudo documentado; enumeração e autenticação bem-sucedida não confirmadas nesta revisão.

**Mitigação:** restringir exposição do SMB, desativar SMBv1, aplicar políticas de senhas únicas, revisar permissões e monitorar falhas distribuídas entre contas.

## 7. Resultados e limitações

| Etapa | Situação |
|---|---|
| Ambiente virtualizado | Inicialização e configuração isolada do libvirt registradas |
| Interface e análise do DVWA | Evidências coletadas |
| Medusa no cenário Web | Teste relatado; resultado inconclusivo |
| FTP | Estudo conceitual |
| SMB e password spraying | Estudo conceitual |
| Recomendações de prevenção | Documentadas |

Não foram incluídos comandos operacionais de tentativa de credenciais, listas de senhas ou registros brutos de sessão na versão pública. A proposta flexível do desafio permite apresentar estudos e reflexões; esta entrega não afirma a conclusão prática dos três cenários.

## 8. Evidências

A pasta `images/` contém capturas selecionadas para publicação. O [índice de evidências](EVIDENCIAS.md) descreve também as 40 capturas originais, mantidas no ZIP de origem para revisão privada. A [análise detalhada do DVWA](docs/analise-dvwa.md) complementa este README.

## 9. Conclusão

O principal aprendizado foi distinguir a execução de uma ferramenta da comprovação de um resultado. A experiência com o falso sucesso do Medusa reforçou a importância da validação independente, da documentação de limitações e da adoção de controles preventivos. A validação do teste Web permanece como atividade futura.

## 10. Referências indicadas pelo desafio

- [Material da DIO](https://hermes.dio.me/files/assets/2dd3d3ad-b7e5-4325-8d1d-ddd8e7205fea.pdf)
- [Kali Linux](https://www.kali.org/)
- [DVWA](http://www.dvwa.co.uk/)
- [Medusa](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap](https://nmap.org/book/)
- [GitHub Docs](https://docs.github.com/)

Links reproduzidos da proposta do desafio, sem verificação externa nesta revisão.
