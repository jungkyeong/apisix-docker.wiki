### openssl-import 원리 설명

1. apisix: 라우팅, 인증, 속도 제한 등을 관리하는 API 게이트웨이 소프트웨어
2. apisix는 기본적으로 OpenResty으로 돌아가고 OpenResty 은 nginx를 기반으로 함 그리고 nginx는 시스템의 openssl 라이브러리를 통해 암호화 적용
- OpenResty: Nginx에 LuaJIT(Lua 언어로 작성된 스크립트)를 결합하여 고성능 웹 애플리케이션 서버로 만든 플랫폼
3. Docker 내에 빌드된 openssl 등록 후 해당 openssl 을 사용하도록 환경 변수를 설정했음 (아래 내용 참고)
- RUN echo "/usr/local/openssl-3.5.4/lib64" > /etc/ld.so.conf.d/openssl-3.5.4.conf && \
    ldconfig
- ENV PATH="/usr/local/openssl-3.5.4/bin:$PATH"
- ENV LD_LIBRARY_PATH="/usr/local/openssl-3.5.4/lib64:$LD_LIBRARY_PATH"

4. config.yaml cipher suite
- apisix 게이트웨이에서 사용할 암호화 알고리즘
- TLS 1.3 사용 시, openssl 에서 kyber를 사용하도록 기본 설정되어 있음

5. Negotiated TLS1.3 group: X25519MLKEM768
- X25519 (기존 ECDH) 과 ML-KEM-768 (양자내성 KEM) 이 결합된 하이브리드 키교환 방식

### 검증 테스트
`LD_LIBRARY_PATH=$HOME/pqc_test/kyber-gateway/apisix-docker/openssl/openssl-3.5.4 $HOME/pqc_test/kyber-gateway/apisix-docker/openssl/openssl-3.5.4/apps/openssl s_client -connect localhost:9204 -tls1_3`




