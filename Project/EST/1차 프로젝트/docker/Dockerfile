# 일단 alpine 이미지 쓸거야.
FROM nginx:alpine

# 환경설정파일, 웹페이지
COPY ./default.conf /etc/nginx/conf.d/default.conf
COPY ./html /var/www/html

# 80으로 받음
# 이었지만 이제 루트로 실행 안하니까 권한 거부 오류 있음 >> 8080으로 수정.
EXPOSE 8080

#독유저 만들고 권한 한다~
RUN adduser -D docuser && \
    chown -R docuser:docuser /var/www/html /var/cache/nginx /var/log/nginx /etc/nginx/conf.d && \
    touch /var/run/nginx.pid && \
    chown -R docuser:docuser /var/run/nginx.pid

# 독유저로 실행하거야~
USER docuser

