# OmniRoute.jM
## Como o OmniRoute funciona

O OmniRoute é um gateway de inteligência artificial que reúne diferentes provedores de modelos em uma única API compatível com os formatos OpenAI e Anthropic. Assim, ferramentas de desenvolvimento e aplicações podem acessar vários modelos usando um único endereço.

Depois de iniciar o OmniRoute, conecte as contas ou chaves de API dos provedores que deseja usar. Em seguida, configure sua ferramenta para enviar as solicitações ao endpoint local do OmniRoute, como `http://localhost:20128/v1`.

Para cada solicitação, o OmniRoute escolhe um provedor conforme a estratégia de roteamento configurada. Se um provedor atingir o limite de uso ou ficar indisponível, o sistema pode tentar outro provedor compatível. O painel permite acompanhar provedores, modelos e cotas disponíveis.

Em resumo, o OmniRoute centraliza o acesso a modelos de IA, facilita a troca entre provedores e ajuda a manter as aplicações funcionando quando há limites ou falhas. As contas, credenciais, limites e condições de uso continuam sendo definidos por cada provedor.
