# SR Orçamentos 1.0
Aplicativo estático PWA, sem dependências, sem servidor e sem login. Dados locais no navegador (localStorage).

## Publicação
1. Extraia o ZIP. Crie um repositório GitHub e envie os arquivos da pasta (index.html na raiz). Não envie backups, dados de clientes ou arquivos pessoais.
2. Na Netlify: Add new project → Import an existing project → GitHub → escolha o repositório. Deixe comando de build vazio e diretório de publicação `.`. Alternativamente, use o deploy manual da pasta extraída.
3. Abra a URL HTTPS. Para instalar, use o menu do navegador. O modo offline fica disponível após o cache inicial.

## Uso
Selecione o consultor; cadastre lentes e armações reais; crie propostas alternativas e salve. Para PDF, clique Gerar PDF e selecione Salvar como PDF na janela de impressão (desative cabeçalhos e rodapés do navegador se desejar). O parcelamento é estimativo, sem cálculo de juros; informe as condições reais. Opções de orçamento não são somadas entre si.

Configurações permite inserir logo oficial, telefone, endereço e validade. A marca inicial é tipográfica, não a logo oficial. O endereço inicial é o informado anteriormente para Osasco; confirme antes de usar. Catálogo começa vazio, sem preços inventados.

## Dados e privacidade
Histórico, catálogo e clientes ficam no perfil do navegador e na origem do site. Não há sincronização entre dispositivos nem autenticação. Os marcadores não são controle de acesso. Use somente em equipamento autorizado pela empresa. Faça backups JSON periódicos em local protegido, fora do GitHub. Importação substitui os dados. Limpeza do navegador ou troca de domínio pode causar perda dos dados locais. Não armazene receitas nem dados de saúde. Não há integração Linx. Para backend futuro, será necessário autenticação e armazenamento persistente, não apenas publicar no GitHub/Netlify.
