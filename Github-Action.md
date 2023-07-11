### Github Actions용 Token 생성

토큰이 있어야 실행할 수 있는 script용 token 생성 

1. 내 계정에서 토큰을 만든다.   
   User > Settings > Developer settings > Personal access tokens > Generate new token 
2. 생성된 token 복사    
3. token을 사용하고 싶은 repo > Settings > Secrets > New secret    
   `token: "${{ secrets.ACTION_TOKEN }}"`