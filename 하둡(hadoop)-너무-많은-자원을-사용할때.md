
특정 테스트가 전체 클러스트를 잡아 먹어 다른 잡이 전혀 실행이 안될때
아래와 같이 설정을 하면
일정 비율만 사용하여 job이 실행됨

 
-D mapreduce.job.running.map.limit=500 \
-D mapreduce.job.running.reduce.limit=500 \
