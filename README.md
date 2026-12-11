# Escala Carrinhos

Gestor local de horários, dias da semana, carrinhos, display e locais de uso, feito em arquivo único (`index.html`) para rodar direto no navegador.

## Como usar

1. Abra o arquivo `index.html` diretamente no navegador (ou sirva a pasta localmente, por exemplo com `python -m http.server 8181`).
2. Clique em qualquer horário ou espaço **Livre** para agendar, editar ou remover.
3. Arraste cards na grade para mover entre dias, períodos ou carrinhos.
4. Use **🖼️ Exportar PNG** ou **💬 Texto WhatsApp** para gerar a tabela ou lista de locais e enviar aos participantes.

## Funcionalidades principais

- **Escala Fixa vs. Semana Atual:** alterne entre o modelo permanente e ajustes pontuais da semana.
- **Desfazer (`Ctrl+Z`):** reverta alterações recentes rapidamente.
- **Alertas automáticos:** identifica conflitos de horário no mesmo carrinho, mesma pessoa em dois locais ou dois carrinhos no mesmo ponto no mesmo horário.
- **Participantes:** contagem de turnos/horas por pessoa, seleção rápida por clique e padronização de nomes.
- **Catálogo de Locais:** lista de pontos disponíveis para uso livre, com endereços, exportação em imagem e texto para WhatsApp.
- **Backup:** salvamento automático no navegador + exportação/importação em `.json`.
