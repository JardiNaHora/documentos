# Requisitos e regras de negócio

Comparados com o sistema em 28/12/2026. Os números (RN01, RF01, RNF01) são os de 2023.

| Situação | Significa |
| --- | --- |
| **Pronto** | O sistema faz o que está escrito |
| **Em parte** | Falta alguma coisa, descrita ao lado |
| **Falta** | Ainda não existe |
| **Sem medida** | O texto não diz como conferir |

## O que mudou desde 2023

| Item | Em 2023 | Agora | Fonte |
| --- | --- | --- | --- |
| RN01 | Até 21h55 | Até 22h | [Site do campus](https://portal.ifce.edu.br/campus/maracanau/o-campus/): a última viagem vai de 21h45 a 22h |
| RN06 e RF05 | Aviso a quem está perto | No máximo um aviso a cada 15 minutos | [Decisões](https://github.com/JardiNaHora/frontend/blob/development/docs/DECISOES.md) |
| RF01 | Google Maps | Leaflet e OpenStreetMap | Código do painel |
| RF04 | Todos precisam entrar | O rastreio também abre sem entrar | Código do painel e da API |
| RF07 a RF12 | Não estavam escritos | Registrados aqui, porque já existem | Código do painel e da API |

## Regras de negócio

| Nº | Regra | Situação | Como está hoje |
| --- | --- | --- | --- |
| RN01 | A Jardineira funciona de segunda a sexta-feira, das 7h às 22h. | **Pronto** | A API recusa viagens fora desses dias e horas. Feriados: [dúvida 3](DUVIDAS.md#3-em-quais-feriados-não-há-viagem). |
| RN02 | A Jardineira leva de 30 a 40 pessoas por viagem. | **Pronto** | O cadastro de veículo só aceita de 30 a 40 lugares. Veja as [outras dúvidas](DUVIDAS.md#4-outras-dúvidas). |
| RN03 | O trajeto é fixo, entre o campus e a estação Virgílio Távora. | **Pronto** | Há dois percursos: do campus para a estação e da estação para o campus. |
| RN04 | O cadastro pede um e-mail válido e uma senha de 6 caracteres ou mais. | **Em parte** | A API confere os dois. O painel não tem tela de cadastro: a conta nova é criada com o Google. |
| RN05 | A pessoa confirma o cadastro por um link enviado ao e-mail. | **Em parte** | A API envia o link, que vale 24 horas. O painel não tem a tela que o link abre. |
| RN06 | A pessoa escolhe se quer receber avisos no celular e dá a permissão. | **Em parte** | A API guarda a escolha. O painel ainda não pede a permissão nem registra o celular. |
| RN07 | O sistema guarda os horários do dia: percurso, quantidade de viagens, início e término das viagens. | **Em parte** | O quadro de horários fica no código do painel, copiado do site do campus. A API não o guarda. Falta a quantidade, que o site não informa. |
| RN08 | A quantidade de viagens é um número inteiro, zero ou mais, e diz quantas vezes o veículo fez o percurso no dia. | **Pronto** | A API aceita zero. A tela "Viagens feitas" pede pelo menos 1. |
| RN09 | O percurso é um texto com o nome do trajeto e o sentido. | **Em parte** | O registro de viagens feitas não guarda o percurso. Ele existe em outro cadastro da API, que o painel não usa. |
| RN10 | O início e o término têm data e hora, no formato DD/MM/AAAA HH:MM. | **Em parte** | A API aceita esse formato e exige o término depois do início, no mesmo dia. Cada registro soma várias viagens, com um só início e um só término. |
| RN11 | O sistema confere os dados e, se houver erro, avisa e pede a correção. | **Pronto** | O painel e a API conferem. O que a pessoa digitou não se perde. |

### Horários

Copiados do [site do campus](https://portal.ifce.edu.br/campus/maracanau/o-campus/) em 28/12/2026. São iguais aos do painel.

| Turno | Início das viagens | Término das viagens | Percurso |
| --- | --- | --- | --- |
| Manhã | 7h | 8h15 | Metrô para o campus |
| Manhã | 9h45 | 10h | Campus para o metrô |
| Manhã | 10h | 10h15 | Metrô para o campus |
| Manhã | 11h40 | 12h20 | Campus para o metrô |
| Tarde | 13h | 13h40 | Metrô para o campus |
| Tarde | 15h30 | 16h15 | Campus para o metrô |
| Tarde | 17h | 18h05 | Campus para o metrô |
| Noite | 18h20 | 18h30 | Metrô para o campus |
| Noite | 20h10 | 20h35 | Campus para o metrô |
| Noite | 21h45 | 22h | Campus para o metrô |

Segundo o mesmo site, o transporte é gratuito, para alunos, servidores e terceirizados do IFCE, "em especial de Maracanaú". O aluno mostra a carteira estudantil; os outros, o crachá. Aluno sem carteira se cadastra na coordenadoria de Infraestrutura do campus. O painel não mostra essa informação.

## Requisitos funcionais

### De 2023

| Nº | O sistema deve | Situação | Como está hoje |
| --- | --- | --- | --- |
| RF01 | Mostrar o mapa com o trajeto e a posição do veículo. | **Em parte** | O mapa mostra as duas paradas e o ônibus. As ruas só aparecem depois de um aviso. Falta desenhar o caminho pelas ruas. |
| RF02 | Atualizar a posição em tempo real, com os dados do aparelho do ônibus. | **Pronto** | O painel busca a posição a cada 2 segundos. Depois de 30 segundos sem sinal, o ônibus sai do mapa. Falta testar com o aparelho na rua. |
| RF03 | Mostrar informações do veículo, como a previsão de chegada. | **Em parte** | A API calcula a previsão, mas o painel não a mostra. O painel diz se o ônibus está perto do campus, perto do metrô ou no meio do caminho. |
| RF04 | Permitir cadastro e entrada com e-mail e senha. | **Em parte** | Dá para entrar com e-mail e senha ou com o Google. Faltam as telas de cadastro e de recuperar a senha. A API também aceita o GitHub, mas o painel não tem esse botão. |
| RF05 | Avisar no celular quando o veículo estiver perto do ponto da pessoa. | **Em parte** | A API avisa a até 500 metros. Falta o painel registrar o celular e o ponto da pessoa. Sem isso, o aviso não é criado. |
| RF06 | Dar à administração relatórios com velocidade média, número de viagens e quilômetros no mês. | **Em parte** | O painel mostra viagens e quilômetros do período e gera um PDF. A velocidade média só existe na API. |

### Já existem e não estavam escritos

| Nº | O sistema deve | Quem usa |
| --- | --- | --- |
| RF07 | Mostrar os horários por dia e a próxima viagem em cada sentido. | A próxima viagem, todos; os horários por dia, quem entrou |
| RF08 | Permitir cancelar ou acrescentar viagens em alguns dias (ocorrência) e desfazer. Quem não entrou vê a mudança, sem o motivo. | Administração registra; todos veem |
| RF09 | Mostrar o histórico de viagens por mês. | Quem entrou |
| RF10 | Permitir registrar, corrigir e apagar viagens feitas e veículos, e desfazer. | Administração |
| RF11 | Permitir dar e retirar os acessos de motorista e de administração. Sempre sobra uma pessoa na administração. | Administração |
| RF12 | Continuar mostrando os horários previstos quando o servidor não responde, com um aviso. | Todos |

## Requisitos não funcionais

| Nº | O sistema deve | Situação | Como está hoje |
| --- | --- | --- | --- |
| RNF01 | Adaptar-se ao tamanho da tela. | **Pronto** | Testado em nove tamanhos simulados. Falta testar em um celular de verdade. |
| RNF02 | Proteger os dados contra acesso não autorizado. | **Em parte** | A API confere a permissão, não guarda a senha em texto legível e limita as tentativas de entrada. O que falta está nas [pendências](https://github.com/JardiNaHora/frontend/blob/development/docs/PENDENCIAS.md). |
| RNF03 | Ser confiável: estar disponível e com informações consistentes. | **Sem medida** | Só a demonstração está no ar. Falta escolher a hospedagem. |
| RNF04 | Ser fácil de usar. | **Sem medida** | O projeto segue a WCAG 2.2 AA, um padrão de acessibilidade. Falta testar com um leitor de tela. |
| RNF05 | Suportar mais usuários, dados e funções. | **Sem medida** | Não houve teste de carga. |
| RNF06 | Ter internet no aparelho do ônibus, com GPS Neo-6Mv2 e sensor MPU-6050. | **Em parte** | A API recebe os dados de um ESP32, que precisa de uma chave. O programa do aparelho não está nos repositórios do painel, da API ou destes documentos. |
