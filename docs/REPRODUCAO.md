# Reprodução e consulta

O relatório individual funciona no Colab sem montagem do Drive. Tabelas agregadas estão incorporadas e figuras originais são carregadas do repositório ou da pasta figures/ local.

Para reproduzir a computação original, obtenha os dados oficiais e os arquivos compartilhados de particionamento V5 e folds C1/C2. Prepare uma cópia de trabalho da estrutura indicada pelas variáveis BASE e pelos caminhos documentados nos notebooks; monte o Google Drive no Colab. Execute os sete cadernos na ordem registrada. Algumas células dependem de artefatos e do estado do ambiente construídos anteriormente; a reprodução integral requer os insumos e checkpoints do desenvolvimento. Não execute sobre resultados finais arquivados. A lista requirements.txt é orientativa, sem lock de versões: o ambiente e a configuração registrados em cada notebook devem ser conferidos. Nenhuma recalibração, ajuste de limiar ou treinamento deve usar o conjunto independente.

A auditoria final privada registrou 9 etapas aprovadas, 24 artefatos congelados e 373 arquivos empacotados. A publicação agrega as métricas e figuras, e não fornece os arquivos privados de inferência. A organização não foi seguida de uma nova execução completa dos treinamentos.
