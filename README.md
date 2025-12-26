# vynixc-discord-cmd
Processador de comandos para o plugin SA-MP Discord Connector, com API compacta e moderna.

- Autor das melhorias: RickZin021
- Discord: https://discord.gg/bwVgPFMuTa
- GitHub: https://github.com/VynixC

## Instalação
- Copie o arquivo `vynixc-discord-cmd.inc` para sua pasta de includes (`pawno/include` ou conforme seu setup).
- Certifique-se de que o plugin `discord-connector` está instalado e carregado.

## Inclusão
```pawn
#include <a_samp>
#include <discord-connector>
#include <vynixc-discord-cmd>
```

### Suporte open.mp
Este include é totalmente compatível com **open.mp**.
Basta substituir `#include <a_samp>` por `#include <open.mp>` no seu script:
```pawn
#include <open.mp>
#include <discord-connector>
#include <vynixc-discord-cmd>
```
O código foi otimizado para respeitar `const correctness`, garantindo compilação limpa no compilador moderno do open.mp.

## Configuração
- Prefixo padrão: `!`
- Prefixo multi-caracter: defina antes do include
```pawn
#define VCM_PREFIX_STR "!!"
```
- Case-sensitive:
```pawn
#define VCM_STRICT_CASE
```
- Permitir comandos de bots:
```pawn
#define VCM_ALLOW_BOTS
```

## API
- Macro de comando:
```pawn
VCM:comando(user, channel, params[]);
```
- Embed Helpers:
```pawn
// Cria e envia básico
SendSimpleEmbed(channel, "Título", "Descrição", 0x3498DB);

// Embed Builder
new DCC_Embed:embed = VCM_CreateEmbed("Título", "Desc", 0xFF0000);
VCM_AddEmbedField(embed, "Campo", "Valor", true);
VCM_SetEmbedFooter(embed, "Rodapé");
VCM_SetEmbedImage(embed, "https://url.com/img.png");
VCM_SetEmbedThumbnail(embed, "https://url.com/thumb.png");
VCM_SendEmbed(channel, embed);
```
- Parâmetros e Utilitários:
```pawn
ParamCount(params);
GetParam(params, index, out[], len);
GetInt(params, index);
Float:GetFloat(params, index);
bool:GetBool(params, index);
DCC_User:VCM_GetParamUser(params, index); // Resolve menção <@ID> ou ID
bool:VCM_HasRole(guild, user, "ROLE_ID");
VCM_GetTimeFromString("10m"); // Retorna segundos (600)
VCM_GetPlayerByDiscord(user); // Retorna playerid ou -1 (necessita implementação customizada)
```
- Integração e Logs:
```pawn
// Envia mensagem direta para canal por ID
VCM_SendToChannelID("CHANNEL_ID", "Mensagem");

// Envia log formatado (Embed) para canal por ID
VCM_SendLogToChannelID("CHANNEL_ID", "Título", "Texto", 0xFF0000);

// Envia chat do jogo (OnPlayerText) para Discord
VCM_SendGameChatToDiscord("CHANNEL_ID", playerid, text);

// Envia log de comando (OnPlayerCommandText) para Discord
VCM_SendCommandLogToDiscord("CHANNEL_ID", playerid, cmdtext);

// Helper para obter canal por ID string
DCC_Channel:VCM_GetChannelById("CHANNEL_ID");
```
- Aliases:
```pawn
VCM_RegisterAlias("p", "ping");
```
- Mensagem do comando:
```pawn
DCC_Message:VCM_GetCommandMessageId();
```
- Callbacks (opcionais):
```pawn
forward OnVynixcCommandAttempt(DCC_User:user, DCC_Channel:channel, cmdtext[]);
forward OnVynixcCommandPerformed(DCC_User:user, DCC_Channel:channel, cmdtext[], success);
```

## Exemplos
### Ping básico
```pawn
VCM:ping(user, channel, params[]) {
    Send(channel, "pong");
    return 1;
}
```

### Prefixo “!!”, alias e parâmetros
```pawn
#define VCM_PREFIX_STR "!!"
#include <a_samp>
#include <discord-connector>
#include <vynixc-discord-cmd>

public OnGameModeInit() {
    VCM_RegisterAlias("p", "ping");
    return 1;
}

VCM:ping(user, channel, params[]) {
    if(ParamCount(params) == 0) {
        Usage(channel, "SYNTAX: !!ping [\"mensagem\"]");
        return 1;
    }
    new msg[128];
    if(GetParam(params, 0, msg, sizeof(msg))) {
        Send(channel, msg);
    }
    return 1;
}
```

### Embed simples
```pawn
VCM:info(user, channel, params[]) {
    SendSimpleEmbed(channel, "Info", "Servidor online", 0x2ECC71);
    return 1;
}
```

### Deletar a mensagem do comando
```pawn
VCM:delete(user, channel, params[]) {
    new DCC_Message:message = VCM_GetCommandMessageId();
    DCC_DeleteMessage(message);
    Send(channel, "Comando removido.");
    return 1;
}
```

### Sistema Completo de Moderação (!mute)
```pawn
VCM:mute(user, channel, params[]) {
    // Verifica permissão
    new DCC_Guild:guild;
    DCC_GetChannelGuild(channel, guild);
    if(!VCM_HasRole(guild, user, "ID_CARGO_MOD")) return Send(channel, "Sem permissão!");

    // Validação
    if(ParamCount(params) < 3) return Usage(channel, "!mute [@user] [motivo] [tempo (ex: 10m, 1h)]");

    new DCC_User:target = VCM_GetParamUser(params, 0);
    if(!target) return Send(channel, "Usuário inválido!");

    new reason[64], timeStr[16];
    GetParam(params, 1, reason, sizeof(reason));
    GetParam(params, 2, timeStr, sizeof(timeStr));

    // Conversão de tempo
    new seconds = VCM_GetTimeFromString(timeStr);
    
    // Log com Embed
    new DCC_Embed:embed = VCM_CreateEmbed("Silenciamento", "Usuário mutado.", 0xE67E22);
    new userName[32];
    DCC_GetUserName(target, userName);
    
    VCM_AddEmbedField(embed, "Alvo", userName, true);
    VCM_AddEmbedField(embed, "Motivo", reason, true);
    VCM_AddEmbedField(embed, "Duração", timeStr, true);
    VCM_SendEmbed(channel, embed);
    return 1;
}
```

### Integração (!perfil)
```pawn
VCM:perfil(user, channel, params[]) {
    new DCC_User:target = user;
    if(ParamCount(params) > 0) target = VCM_GetParamUser(params, 0);

    new playerid = VCM_GetPlayerByDiscord(target);
    if(playerid == -1) return Send(channel, "Usuário não vinculado ou offline.");

    new name[24], score;
    GetPlayerName(playerid, name, sizeof(name));
    score = GetPlayerScore(playerid);

    new DCC_Embed:embed = VCM_CreateEmbed("Perfil", name, 0x3498DB);
    new str[32]; format(str, sizeof(str), "%d", score);
    VCM_AddEmbedField(embed, "Nível", str, true);
    VCM_SendEmbed(channel, embed);
    return 1;
}
```

### Logs e Chat Ao Vivo (Game -> Discord)
```pawn
#define CANAL_CHAT "123..."
#define CANAL_LOGS "456..."

public OnPlayerText(playerid, text[]) {
    VCM_SendGameChatToDiscord(CANAL_CHAT, playerid, text);
    return 1;
}

public OnPlayerCommandText(playerid, cmdtext[]) {
    VCM_SendCommandLogToDiscord(CANAL_LOGS, playerid, cmdtext);
    return 0;
}
```

## Observações
- Retrocompatibilidade com seu fluxo atual: este include funciona ao lado de projetos que já usam `discord-connector`.
- Embeds exigem suporte do plugin; caso não haja, use `Send`.

## Créditos
- Melhorias e documentação: RickZin021
- Discord: https://discord.gg/bwVgPFMuTa
- GitHub: https://github.com/VynixC
