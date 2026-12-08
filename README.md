# Exemplos de AWS CloudFormation

Reuni aqui os primeiros templates que usei para estudar CloudFormation. Cada arquivo cobre um cenário que pode ser lido e validado separadamente.

| Exemplo | O que o template descreve | O que revisar antes de implantar |
| --- | --- | --- |
| [S3 para site estático](s3/bucket-s3-simple.yaml) | Bucket, documento de índice, página de erro e URL do site nos outputs. | O nome do bucket é fixo e precisa ser globalmente único. O exemplo usa uma ACL pública. Para executar em uma conta atual, adapte a estratégia de publicação aos controles de acesso do S3 da sua conta. |
| [Servidor EC2](ec2/server-ec2.yaml) | Instância EC2 e security group para HTTP e SSH. | Confira a AMI e a chave na região escolhida. O exemplo abre SSH para qualquer origem. Restrinja a regra antes de implantar. |
| [Aplicação de exemplo para Kinesis](kinesis/kinesis-stream-exemplo.yaml) | Stream, tabelas DynamoDB, instância EC2 e perfil IAM. | Confira a chave SSH, as AMIs e a disponibilidade do pacote indicado por `ApplicationArchive`. Revise também as permissões IAM e o CIDR de SSH. |
| [MySQL no RDS com monitoramento](rds/rds_mysql_alarmes_mutliAZ_monitoramento.yml) | Instância MySQL com opção Multi-AZ, Secrets Manager, notificações SNS e alarmes do CloudWatch. | Confira a VPC, as sub-redes, a role de monitoramento `rds-monitoring-role` e os parâmetros de acesso, backup e alertas. |

## Por onde começar

O template S3 é o menor exemplo. Abra o arquivo e localize `AWS::S3::Bucket`, `WebsiteConfiguration` e os outputs `WebsiteURL` e `S3BucketSecureURL`. Com a AWS CLI autenticada, valide o arquivo sem criar uma stack:

```sh
aws cloudformation validate-template \
  --template-body file://s3/bucket-s3-simple.yaml
```

A validação verifica o template, mas a criação dos recursos ainda depende da configuração da conta, da região e das permissões. Consulte a [referência de validate-template](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/validate-template.html).

## Como conferir e limpar uma stack

Se decidir provisionar um exemplo, revise a coluna de pré-requisitos, use uma conta de laboratório e confira os recursos e custos previstos no *change set* antes de executá-lo.

Em **CloudFormation → Stacks**, abra sua stack. A aba **Events** explica o andamento ou a falha de cada recurso. A aba **Resources** mostra o que foi criado e **Outputs** exibe as informações que o template declara. No exemplo S3, verifique a configuração do site e os outputs. O template cria a infraestrutura, e o HTML precisa ser enviado ao bucket à parte.

Ao terminar, exclua a stack e acompanhe os eventos até a conclusão. Um bucket com objetos precisa ser esvaziado antes da exclusão. Se usar o exemplo de RDS, verifique também se ficaram snapshots ou outros recursos retidos.
