feat(marco4): variáveis novas, modelo estrela ampliado e ambiente refeito

- ETL renomeado para 1-ETL_Marco4.py, com a lógica de limpeza e validação mantida
- Novas variáveis reais derivadas do Start_Time: periodo_dia, tipo_dia, feriado
  e tipo_feriado (feriados federais e datas festivas dos EUA)
- Novas variáveis fictícias com semente fixa (2026): tipo_veiculo,
  faixa_etaria_condutor e qtd_veiculos (60% dos graves com 3 a 5 veículos)
- dim_tempo agora tem uma linha por data + hora, com período, tipo de dia e feriado
- Novas dimensões dim_veiculo e dim_condutor (fictícias)
- fato_acidente ganhou id_original (ID do Kaggle), qtd_veiculos e duracao_min
- Registros sem Start_Time passam a ser rejeitados
- ETL e carga mostram o progresso no terminal
- Carga roda em uma única transação, confere a contagem de linhas e executa ANALYZE
- docker-compose: postgres na rede python_default (corrige a conexão com o Metabase)
- Banco e Metabase recriados do zero (conexão: host postgres, porta 5432)