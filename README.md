# Pentest em laboratório — DVWA

## Objetivo

Documentar uma avaliação educacional de segurança de autenticação em uma aplicação deliberadamente vulnerável (Damn Vulnerable Web Application — DVWA), registrando observações, limitações e recomendações defensivas.

## Escopo e ambiente

As capturas mostram a interface do DVWA, ferramentas de desenvolvimento do navegador e registros de terminal. O trabalho é apresentado como exercício de laboratório, não como avaliação de sistemas de terceiros. Não foram verificadas independentemente a configuração de rede, as versões das ferramentas ou a autorização do ambiente.

## Metodologia

- Observação da interface de autenticação e da área Brute Force do DVWA.
- Inspeção visual de código apresentado pela aplicação e de registros HTTP.
- Registro das saídas de ferramentas de teste de autenticação.
- Separação entre evidência observada e conclusão validada.

## Resultados

| Item | Situação |
| --- | --- |
| Interface de login do DVWA | Registrada em capturas |
| Área Brute Force | Registrada em capturas |
| Código apresentado pela aplicação | Registrado em capturas |
| Respostas HTTP e registros de terminal | Coletados |
| Validação do resultado do Medusa | Inconclusiva |

## Limitação: falso positivo de autenticação

Durante o trabalho, foi relatado um problema de falso sucesso no Medusa. Uma indicação de sucesso emitida pela ferramenta não comprova, por si só, que uma sessão autenticada foi estabelecida. A causa exata não foi determinada. Por isso, não se afirma descoberta de credenciais, comprometimento de contas ou exploração bem-sucedida com essa ferramenta.

## Recomendações defensivas

- Aplicar limitação de tentativas de autenticação e monitoramento de falhas.
- Adotar autenticação multifator quando aplicável.
- Utilizar armazenamento seguro de senhas e políticas adequadas de credenciais.
- Monitorar eventos de autenticação e revisar a gestão de sessões.
- Validar resultados de testes com evidências independentes antes de classificá-los como achados confirmados.

## Evidências

As 40 capturas fornecidas estão organizadas por assunto em `evidencias/`. Consulte o [índice de evidências](EVIDENCIAS.md) para localizar os arquivos. Os nomes originais foram mantidos com prefixos numéricos.

**Atenção:** as capturas originais podem conter informações de sessão, credenciais de laboratório ou endereços internos. Revise e oculte informações sensíveis antes de publicar o repositório.

## Conclusão

O exercício documenta a observação da aplicação e a coleta de evidências relacionadas à autenticação. A validação do Medusa permanece pendente; portanto, o trabalho não deve ser interpretado como confirmação de um ataque bem-sucedido. As recomendações são preventivas e não representam controles cuja ausência tenha sido comprovada.
