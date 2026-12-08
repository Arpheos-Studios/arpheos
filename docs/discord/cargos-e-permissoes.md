# Cargos e permissões

O proprietário mantém a responsabilidade pelo servidor. O cargo **Administração** deve ser concedido somente a quem precisa configurar acessos e garantir continuidade. Os demais cargos recebem permissões específicas.

## Hierarquia proposta

```text
Administração
Moderação
Equipe Arpheos
Testadores                 criar quando o programa existir
Interesse: Jogos           opcional, sem privilégios
Interesse: Software        opcional, sem privilégios
@everyone
```

O proprietário do servidor é uma condição da conta, não precisa ser reproduzida como um cargo decorativo. Uma mesma pessoa pode acumular Equipe Arpheos e Moderação. Não adicionar cargos por quantidade de mensagens no lançamento.

## Matriz de acesso

**L:** ler/ver. **E:** enviar. **T:** responder em tópicos. **M:** moderar. **—:** sem acesso. A tabela mostra o acesso de cada cargo isoladamente; acumular cargos combina as permissões.

| Espaço | `@everyone` | Equipe Arpheos | Moderação | Testadores | Interesses | Administração |
|---|---|---|---|---|---|---|
| `#comece-aqui`, `#anuncios` | L | L/E | L/M | L | Igual a `@everyone` | L/E/M |
| `#geral`, `#ajuda-e-bugs`, `#ideias-e-feedback` | L/E/T | L/E/T | L/E/T/M | L/E/T | Igual a `@everyone` | L/E/T/M |
| `#projetos-e-devlogs` | L/T | L/E/T | L/T/M | L/T | Igual a `@everyone` | L/E/T/M |
| Voz Comunidade | Conectar/falar | Conectar/falar | Conectar/falar/moderar | Conectar/falar | Igual a `@everyone` | Completo |
| `#planejamento`, voz Reunião | — | L/E ou conectar/falar | — | — | — | Completo |
| `#moderacao` | — | — | L/E | — | — | Completo |
| `#orientacoes-de-teste`, se criado | — | L/E | — | L | — | Completo |
| `#relatos-de-teste`, se criado | — | L/E/T | — | L/E/T | — | Completo |

Na categoria TESTES, a moderação só recebe acesso se houver necessidade e autorização interna. Esse acesso não deve ser um efeito colateral de moderar os chats públicos.

## Configuração passo a passo

### 1. Base de membros

- Permitir visualizar os canais públicos e ler seu histórico.
- Permitir enviar mensagens nos chats de conversa e usar voz em Comunidade.
- Desativar para `@everyone`: Administrador, Gerenciar servidor, Gerenciar cargos, Gerenciar canais e menções a `@everyone`/`@here` e todos os cargos.
- Reservar a criação de convites à equipe no lançamento. A distribuição de convites pode ser revista depois.
- Em `#comece-aqui` e `#anuncios`, negar a `@everyone` enviar mensagens e criar tópicos; permitir publicação à Equipe Arpheos.
- Em `#projetos-e-devlogs`, negar postagem no canal principal aos membros, permitir respostas em tópicos e permitir que a equipe crie os tópicos.

### 2. Área interna

1. Na categoria **EQUIPE — PRIVADO**, negar **Ver canal** a `@everyone` e permitir à Administração.
2. Em `#planejamento` e voz **Reunião**, permitir **Ver canal** à Equipe Arpheos. Na voz, permitir conectar e falar.
3. Em `#moderacao`, permitir **Ver canal** à Moderação, além da Administração.
4. Preservar as substituições de cada chat: as diferenças entre planejamento e moderação são intencionais. Não sincronizar novamente tudo com a categoria sem revisar o resultado.
5. Não conceder nenhuma permissão adicional de visualização aos cargos de interesse.

### 3. Moderação

Conceder **Gerenciar mensagens**, **Gerenciar tópicos** e **Moderar membros** para suspensões temporárias. Para a voz pública, conceder silenciar, ensurdecer e mover membros quando necessário.

Expulsão e banimento podem ficar inicialmente com a Administração. Se forem delegados, definir quem pode usá-los e registrar o motivo em `#moderacao`. Não conceder Administrador, Gerenciar servidor ou Gerenciar cargos ao cargo de moderação por conveniência.

Manter o cargo de Moderação acima dos cargos que ele precisa moderar. As ferramentas de moderação respeitam a hierarquia, e não devem ser usadas para contornar a responsabilidade da gestão.

### 4. Testes e interesses

Na categoria TESTES, negar **Ver canal** a `@everyone`; permitir à Equipe Arpheos, Administração e Testadores. Aplicar escrita separadamente nos canais de orientação e relatos.

Os cargos **Interesse: Jogos** e **Interesse: Software** servem apenas para segmentar avisos. Atribuí-los manualmente no começo é suficiente. Restringir quem pode mencioná-los e evitar notificações de toda a comunidade para atualizações de um único projeto.

## Verificação antes dos convites

- [ ] Membro comum encontra os seis chats públicos e pode usar a voz Comunidade.
- [ ] Membro comum lê os anúncios, mas não publica neles.
- [ ] Membro comum responde a um tópico do devlog, mas não cria uma publicação principal.
- [ ] Membro comum não vê planejamento, moderação, reunião nem testes.
- [ ] Os cargos de interesse não alteram o acesso a espaços privados.
- [ ] Testador vê somente os espaços públicos e os testes aos quais foi convidado.
- [ ] Equipe sem Moderação não vê o registro de moderação.
- [ ] Moderador sem Equipe não vê o planejamento interno.
- [ ] Uma conta de teste confirma os acessos; testar apenas com a conta proprietária não é suficiente.

Repetir a revisão quando um cargo, integração ou categoria for alterado. Contas administrativas devem usar autenticação em duas etapas e recuperação sob responsabilidade da empresa.
