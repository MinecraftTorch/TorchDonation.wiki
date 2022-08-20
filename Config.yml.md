# Config.yml 설정
이 페이지는 `config.yml` 을 설정하는 방법에 대해서 언급합니다.

## 파일 위치
`config.yml` 파일은 `./plugins` 폴더의 `./TorchDonation` 폴더 안에 존재합니다.

## 기본 `config.yml`
```
# Torch Donation Plugin By Gooday2die
# https://github.com/gooday2die/TorchDonation
#
# config.yml에 적힌 내용 안읽고 질문하면 답변 안합니다.
# 사용시 라이센스 지우지 마시기 바랍니다.

# 후원 성공시 실행할 명령어
# Placeholder가 있습니다.
# %amount% : 후원한 금액
# %user% : 후원한 유저
# 밑의 두 케이스의 예시는 다음과 같습니다
# /say Gooday2die 님이 10000 만큼 후원하셨습니다!
# /lp user Gooday2die group add VIP
# /coin give Gooday2die 10000
rewardCommands:
  [
  "say %user% 님이 %amount% 만큼 후원하셨습니다!",
  "lp user %user% group add VIP",
  "coin give %user% %amount%"
  ]
# 후원시 서버 전체에 알림을 할지 말지에 대한 여부입니다.
broadcastDonation: true


# DB 설정
# MYSQL DB를 사용할지 여부입니다. DB가 뭔지 모르시면 false 로 놔주세요.
# 만약 MYSQL DB를 사용하지 않는다면 SQLITE3 으로 저장합니다
useMySQL: false
# MYSQL DB 의 IP 입니다
dbIP: "null"
# MYSQL DB 의 username 입니다
dbID: "null"
# MYSQL DB 의 비밀번호입니다
dbPW: "null"
# MYSQL DB 의 DB 이름입니다
dbName: "null"
# MYSQL DB 에서 사용할 prefix 이름입니다.
dbTablePrefix: "null"
```

## 설정
### 후원 보상 설정 - rewardCommands
후원이 확인되었을 때, 플러그인이 실행할 명령어들의 목록을 설정합니다.

Placeholder 를 2개 지원합니다.
- `%user%`: 후원을 한 유저의 이름
- `%amount%`: 후원을 한 금액

> 예를 들어 Gooday2die 가 10000원 후원을 할 경우
- `%user%`는 Gooday2die 이 됩니다.
- `%amount%`는 10000 이 됩니다.

> 예를 들어 후원자에게 다음의 명령어를 실행하고 싶은 경우
- `say Gooday2die 님이 10000 만큼 후원하셨습니다!`
- `lp user Gooday2die group add VIP`
- `coin give Gooday2die 10000`

**명령어는 Console 의 권한으로 실행됩니다**

다음처럼 `config.yml` 을 설정하시면 됩니다.

```
rewardCommands:
  [
  "say %user% 님이 %amount% 만큼 후원하셨습니다!",
  "lp user %user% group add VIP",
  "coin give %user% %amount%"
  ]
```

### 후원 공지 설정 - broadcastDonation
후원이 확인되었을 때, 서버 전체에 후원자에 대한 정보를 알릴지 말지에 대한 여부입니다.

> 예를 들어 Gooday2die 가 10000원 후원을 할 경우

서버 전체에 `[TorchDonation] Gooday2die 님이 10000 원을 후원하셨습니다!` 가 전체 유저에게 채팅으로 갑니다.

- 활성시
```
broadcastDonation: true
```

- 비활성시
```
broadcastDonation: false
```

### DB 설정 - 고급 설정
만일 DB가 뭔지 모르시고, 또 MySQL DB를 사용하지 않으시면 해당 내용은 관련이 없습니다.

기본으로 Sqlite3 DB를 사용합니다.
```
# DB 설정
# MYSQL DB를 사용할지 여부입니다. DB가 뭔지 모르시면 false 로 놔주세요.
# 만약 MYSQL DB를 사용하지 않는다면 SQLITE3 으로 저장합니다
useMySQL: false
# MYSQL DB 의 IP 입니다
dbIP: "null"
# MYSQL DB 의 username 입니다
dbID: "null"
# MYSQL DB 의 비밀번호입니다
dbPW: "null"
# MYSQL DB 의 DB 이름입니다
dbName: "null"
# MYSQL DB 에서 사용할 prefix 이름입니다.
dbTablePrefix: "null"
```