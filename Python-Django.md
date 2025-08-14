### uvicorn/gunicorn의 관계
* gunicorn: 관리서버 느낌(kafka의 zookeeper)
* uvicorn: worker 느낌(kafka의 broker)
* 대규모 시스템에서는 gunicorn + uvicorn 조합으로 쓰는 것이 좋음

### conda activate 없이 실행
* 쉘스크립트에서는 conda init이 로드 되지 않아 conda activate가 되지 않음
* 이를 해결하기 위해 conda 초기화(hook)를 직접 로드하는 방법이 있음
* 또는 직접 해당 환경의 python 또는 uvicorn 실행하는 방법이 있음(이게 더 좋은듯)
```python
# 파이선 모듈 방식으로 실행
아나콘다경로/envs/환경이름/bin/python -m uvicorn app:app --host 0.0.0.0 --port 8000 --workers 4

# 바이너리 직접 실행
아나콘다경로/envs/환경이름/bin/uvicorn app:app --host 0.0.0.0 --port 8000 --workers 4
```


### uvicorn 실행 시 
* --workers 개수 옵션을 통해 멀티워커로 실행할 수도 있음
* pm2를 사용해서 프로세스 관리를 할 수 있음
