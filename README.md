# Elétrica Fácil — PWA

Aplicativo web em português para eletricistas: clientes, produtos/serviços, orçamentos, conversão em vendas, estoque, pesquisa e backup.

## Testar
Abra `index.html` em um navegador para testar as telas e cadastros. Para instalar como PWA e usar offline, publique a pasta em um endereço HTTPS (por exemplo, hospedagem estática). O Service Worker não funciona de forma confiável abrindo o arquivo diretamente por `file://`.

## Instalação
- Android: abra o endereço HTTPS no Chrome e use "Instalar aplicativo" ou "Adicionar à tela inicial".
- iPhone/iPad: abra no Safari, toque em Compartilhar e escolha "Adicionar à Tela de Início".
- Depois da primeira abertura online, os arquivos da aplicação ficam em cache para abrir offline.

## Dados e backup
Os dados são guardados localmente no navegador/dispositivo (localStorage). Não há sincronização entre aparelhos nem armazenamento em nuvem nesta versão. Use "Exportar backup" no painel e guarde o JSON em local seguro. Importar substitui os dados atuais.

## Limitações importantes desta primeira versão
- Vendas criadas a partir de orçamento dão baixa automática no estoque de produtos.
- "Registrar venda" reaproveita o formulário de orçamento; finalize e converta o orçamento em venda.
- Não há emissão de NF-e/NFS-e, integração fiscal, pagamentos, múltiplos usuários ou sincronização.
- O armazenamento local pode ser apagado pelo sistema/navegador; faça backup regularmente.
- Para operação comercial real, valide regras fiscais, segurança e fluxo de estoque antes de depender do sistema.

## Evolução sugerida
Separar interface, regras de negócio e persistência; migrar para IndexedDB; criar backend/API com autenticação e sincronização; adicionar permissões, trilha de auditoria, relatórios, PDF profissional e testes automatizados.
