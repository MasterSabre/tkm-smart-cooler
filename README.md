# TKM Smart Cooler · Telemetria térmica simulada

Explore o efeito da carga sobre CPU, GPU e rotação da ventoinha. Esta versão para navegador adapta o gerador de amostras e a conversão de temperatura do TKM Smart Cooler 0.3.

![Prévia de TKM Smart Cooler](preview.png)

## Como executar

Em **Code → Download ZIP**, baixe e extraia o projeto. Abra `index.html` em um navegador moderno. Não é preciso instalar pacotes, iniciar servidor ou conceder permissões.

## Roteiro de demonstração

1. Troque **Uso leve** por **Jogos** e observe as duas curvas no gráfico.
2. Selecione **Ventoinha** no visor e compare a rotação com o perfil **Carga intensa**.
3. Pause o monitor e exporte a sessão em CSV. As temperaturas exportadas ficam em Celsius, mesmo quando o visor usa Fahrenheit.

A tela começa com dois minutos de histórico sintético. O gráfico exibe as últimas 121 amostras. A sessão mantém até 901 registros em memória. O tempo é contado em passos de um segundo simulado.

## Implementação e testes

A interface usa HTML, CSS responsivo e JavaScript sem dependências. O arquivo `index.html` contém a lógica de simulação, os controles e os testes. A apresentação está em `style.css`.

Abra **Validação da demonstração** e clique em **Executar testes**. Os três casos devem apresentar ✓. Recarregue a página para reiniciar o cenário.

## Limites

As curvas são ilustrativas. Não há acesso a sensores, portas seriais, drivers ou controle de bomba. A latência e as temperaturas não representam medições de um equipamento real.

**Douglas dos Santos Freitas** · [MasterSabre](https://github.com/MasterSabre)
