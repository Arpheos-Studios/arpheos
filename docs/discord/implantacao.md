# Implantação e operação

Este roteiro orienta a configuração manual do servidor. A abertura depende de um responsável por acessos e de alguém disponível para acompanhar a comunidade; as funções podem ser acumuladas.

## Imagens e aplicação

Usar os materiais visuais preparados no repositório e preservar a referência fornecida: símbolo A com órbita, fundo roxo-escuro e detalhes violeta, magenta e ciano. Consultar a [identidade visual](../identidade-visual.md) para os arquivos e critérios de aplicação.

| Peça | Aplicação | Critério de revisão |
|---|---|---|
| Símbolo/avatar | Ícone estático do servidor | Reconhecível em tamanho pequeno e sem cortes no recorte circular |
| Imagem de boas-vindas | Primeira publicação de `#comece-aqui` | Nome legível; acompanhar com o texto de apresentação, regras e mapa de canais |
| Banner horizontal | Banner nativo quando o recurso estiver disponível; também pode ilustrar uma publicação | Não cortar a marca; deixar a área superior discreta para a interface |

O banner nativo é um recurso condicionado ao servidor; a documentação oficial o associa ao nível 2 de impulsos e recomenda proporção **16:9**, com **960 × 540 px** como referência. O servidor pode abrir com ícone e imagem publicada no chat, sem contratar impulsos. [Documentação de banners](https://support.discord.com/hc/en-us/articles/360028716472-Server-Banners)

Não substituir o texto de regras ou instruções por uma imagem. Manter as mesmas informações em texto para leitura, busca e acessibilidade.

## Primeiros 30 dias

| Etapa | Ações | Resultado verificável |
|---|---|---|
| Dias 1–7: estrutura | Definir proprietário e responsáveis; configurar cargos e permissões; criar canais; aplicar ícone; publicar regras e textos iniciais | Servidor utilizável com acessos revisados |
| Dias 8–14: grupo inicial | Convidar um grupo pequeno; observar a entrada; responder às primeiras dúvidas; corrigir descrições e acessos | Pessoas novas encontram onde participar sem orientação individual constante |
| Dias 15–21: conteúdo | Publicar um devlog com material real; fazer uma pergunta específica à comunidade; encaminhar feedback útil para o responsável do projeto | Conversas relacionadas aos produtos e retorno sobre as contribuições |
| Dias 22–30: revisão | Fazer uma demonstração, se houver material; revisar canais, dúvidas pendentes e uso dos cargos; decidir o próximo ciclo | Rotina sustentável e prioridades para o mês seguinte |

Não abrir um programa de testes sem uma versão, instruções, responsável e período definidos. Adaptar o cronograma ao estágio real dos projetos.

## Moderação e segurança

- Definir responsáveis e um substituto para incidentes e acessos.
- Habilitar autenticação em duas etapas nas contas administrativas e manter recuperação sob responsabilidade da empresa.
- Configurar nível de verificação e filtros de segurança adequados ao grupo inicial.
- Abrir a configuração do AutoMod e ajustar filtros e palavras personalizadas em português. Enviar alertas a `#moderacao`; revisar falsos positivos com frequência no início.
- Seguir os requisitos apresentados na interface para recursos de Comunidade e AutoMod. A entrada manual com regras e mapa de canais continua válida enquanto esses recursos são configurados.
- Usar intervenções humanas para contexto, contestação e incidentes; filtros não substituem acompanhamento.
- Não adicionar bots externos no lançamento sem uma necessidade definida e revisão das permissões.

O AutoMod pode bloquear mensagens e enviar alertas a um canal privado. Palavras personalizadas permitem ajustar a moderação ao idioma e aos termos da comunidade. [Documentação do AutoMod](https://support.discord.com/hc/en-us/articles/4421269296535-AutoMod-FAQ)

## Rotina proposta

| Frequência | Atividade | Responsável |
|---|---|---|
| Nos dias de acompanhamento divulgados pela equipe | Verificar dúvidas, alertas e novos relatos; avisar quando uma investigação exigir mais tempo | Comunidade/Moderação |
| Semanal | Publicar resumo curto de progresso; encaminhar bugs e sugestões confirmados para o responsável do projeto | Equipe Arpheos |
| Mensal | Demonstração ou conversa quando houver conteúdo; revisar indicadores e acessos | Equipe e Administração |
| Ao encerrar um teste | Comunicar o fechamento, consolidar relatos e retirar os acessos temporários | Responsável pelo teste |

Não prometer atendimento 24 horas. Ao definir os dias de acompanhamento, publicar essa expectativa em `#ajuda-e-bugs`.

## Acompanhamento simples

Registrar semanalmente participantes que conversaram, dúvidas ainda sem resposta e feedback encaminhado. Na revisão mensal, verificar se a equipe retornou às pessoas com os resultados confirmados e se algum canal está atrapalhando a navegação.

Começar com um registro simples no trabalho interno da equipe. O objetivo é melhorar a experiência e os produtos; o número bruto de membros não deve orientar sozinho as decisões.

## Critérios de abertura

- [ ] A equipe confirma o nome e a apresentação da Arpheos.
- [ ] As mensagens prontas foram revisadas; modelos e exemplos não foram publicados como fatos.
- [ ] Os links publicados foram testados e pertencem aos canais oficiais confirmados.
- [ ] O ícone está legível e as imagens mantêm instruções essenciais também em texto.
- [ ] Os seis chats públicos estão identificados e têm propósito claro.
- [ ] Há pelo menos uma apresentação ou atualização real para iniciar a conversa.
- [ ] Uma conta comum consegue conversar, pedir ajuda e responder a um devlog.
- [ ] Nenhum cargo de membro, testador ou interesse abre acesso à equipe ou à moderação.
- [ ] Alertas de moderação não aparecem publicamente.
- [ ] A administração testou convites e possui uma forma de revogá-los.
- [ ] Existe um responsável pelo primeiro acompanhamento após os convites.

## Pendências antes de divulgar

O repositório confirmado é https://github.com/Arpheos-Studios/arpheos. Definir o convite oficial do Discord, perfis sociais confirmados, projetos a apresentar e canal institucional de contato. Preencher esses dados somente quando existirem; não inventar nomes de produtos, datas ou URLs para completar a apresentação.
