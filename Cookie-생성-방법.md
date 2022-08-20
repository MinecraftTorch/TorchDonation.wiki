# Cookie.json 파일 생성
## 소개
이 플러그인은 컬쳐랜드에 로그인하기 위해서 cookie 파일을 사용합니다. 이 페이지는 해당 쿠키 파일을 생성하는 방법을 알려드리는 페이지입니다.

> 플러그인을 사용하시는 유저분들이 어떤 수준으로 컴퓨터를 사용하지는지 모르기에 최대한 자세히 적었습니다

## 목차
1. Chrome 확장 프로그램 설치
2. 컬쳐랜드 로그인 후 Cookie 추출
3. Cookie 추출 후 `cookies.json` 에 작성 방법
4. 사용 방법

## 1. Chrome 확장 프로그램 설치
Chrome 은 웹 브라우저입니다. 이 웹 브라우저를 사용하며 생성되는 Cookie 들을 추출할 수 있게 해주는 확장 프로그램이 존재합니다. 그 중 이 플러그인에서는 [EditThisCookie](https://chrome.google.com/webstore/detail/editthiscookie/fngmhnnpilhplaeedifhccceomclgfbg) 를 사용합니다.

[여기](https://chrome.google.com/webstore/detail/editthiscookie/fngmhnnpilhplaeedifhccceomclgfbg) 클릭해서 Chrome 웹 스토어에 방문하시면 됩니다.

![td_guide_1](https://user-images.githubusercontent.com/49092508/185736318-45fef1bb-ca9c-4a5e-896f-87acdd931a22.png)

이런식으로 페이지가 있을 건데, 오른쪽 상단 파란색 버튼인 **Chrome에 추가** 버튼을 눌러주세요.

![td_guide_2](https://user-images.githubusercontent.com/49092508/185736346-53ef0af6-ce37-41bf-85a0-64af19236182.png)

여기서 **확장 프로그램 추가** 버튼을 눌러주세요.

![td_guide_3](https://user-images.githubusercontent.com/49092508/185736375-c187537f-08b1-4e1d-9fab-31e8da944014.png)

잘 설치가 되었으면 위의 그림처럼 알림이 뜹니다.

## 2. 컬쳐랜드 로그인 후 Cookie 추출
이제 컬쳐랜드에 로그인할 차례입니다.

[여기 링크](https://m.cultureland.co.kr/mmb/loginMain.do)를 눌러서 로그인 페이지로 넘어갈 수 있습니다.
**반드시 주의하실 사항은 컬쳐랜드 PC 페이지가 아닌 모바일 페이지입니다!**

![td_guide_4](https://user-images.githubusercontent.com/49092508/185736475-a75492ea-3ab5-4280-a35b-bf00c898e272.png)

이 페이지가 모바일 페이지니까, 참고하시기 바랍니다.

![td_guide_5](https://user-images.githubusercontent.com/49092508/185736508-0bec7bb3-681d-4b73-a313-28af1ee9bea0.png)

로그인 정보를 입력한 이후, 반드시 반드시 반드시 로그인 하기 전에 **로그인유지** 버튼을 눌러주셔야 합니다. 

![td_guide_6](https://user-images.githubusercontent.com/49092508/185738441-8ab594f2-2aef-484c-83ca-2e946197ece0.png)

로그인이 성공한 이후 컬쳐랜드 페이지에 들어가시면 주소창 옆에 **퍼즐 모양의 버튼** 을 눌러주세요.

![td_guide_7](https://user-images.githubusercontent.com/49092508/185738498-bb8e0977-6299-4174-8401-3c80cbe475ec.png)

그러면 이런 화면이 나올텐데, 여기서 **EditThisCookie** 를 눌러주세요.

![td_guide_8](https://user-images.githubusercontent.com/49092508/185738573-1d3f18e0-20fa-4fb9-81a8-f927f34b37a2.png)

그러면 또 이런 팝업이 잠시 뜰겁니다. 여기서 빨간 네모 박스 안에 있는 버튼을 눌러주세요.

![td_guide_9](https://user-images.githubusercontent.com/49092508/185738630-cdff3e79-4a43-433e-b7d7-2de6698f9f2d.png)

이렇게 **클립보드에 쿠키 복사됨** 이라는 메세지가 나오면, 쿠키를 성공적으로 추출하신겁니다.

## 3. Cookie 추출 후 `cookies.json` 에 작성 방법
방금 추출된 Cookie 를 이제 `cookie.json`에 작성해야 합니다. `cookie.json` 파일은 플러그인이 설치가 되며 자동으로 생성되는 파일 중에 하나인데, 기본으로는 빈 파일입니다.

`./plugins` 폴더에 들어가셔서 `TorchDonation` 폴더로 들어가주세요. 이후 파일이 총 다음과 같이 있을겁니다.
- `config.yml`
- `cookies.json`
- `data.db`

이 중 이제 `cookies.json` 에 방금 추출한 Cookie를 적어주면 됩니다. 방법은 `cookies.json` 을 *메모장* 또는 *Notepad++* 와 같은 텍스트 에디터를 가지고 열면 됩니다.

파일에 방금 추출한 내용을 붙여넣기 `ctrl + v` 를 통해서 붙여넣어주세요. 

**하나라도 잘못 붙여넣어지면 플러그인이 동작하지 않을 수 있으니 주의하시기 바랍니다**
```json
[
{
    "domain": ".cultureland.co.kr",
    "expirationDate": 1695367152.029603,
    "hostOnly": false,
    "httpOnly": false,
    "name": "_ga",
    "path": "/",
    "sameSite": "unspecified",
    "secure": false,
    "session": false,
    "storeId": "0",
    "value": "",
    "id": 1
},
...
{
    "domain": "m.cultureland.co.kr",
    "expirationDate": 1695362365,
    "hostOnly": true,
    "httpOnly": false,
    "name": "WHATAP",
    "path": "/",
    "sameSite": "unspecified",
    "secure": false,
    "session": false,
    "storeId": "0",
    "value": "",
    "id": 15
}
]

```

## 4. 완료
이제 플러그인을 `reload` 하시거나 서버를 재시작하시면 됩니다.

## FAQ
### `[TorchDonation] cookies.json 파일을 불러올 수 없습니다.`
Cookie 파일을 잘못 붙여넣으셨을 때 생기는 에러입니다. 다시 쿠키를 추출하시고 복사 + 붙여넣기로 `cookies.json` 파일에 복사해주세요.

### `[TorchDonation] 컬쳐랜드 웹사이트에 로그인할 수 없습니다.`
여러가지 경우가 존재합니다
- 로그인시 **로그인유지** 버튼을 누르지 않고 로그인 한 경우
- Cookie 파일을 잘못 추출한 경우
- **로그인유지** 가 만료된 경우. (로그인 유지는 1년간 유지됩니다. 따라서 1년이 지나서는 작동하지 않습니다)

### 기타
- [Issue 페이지](https://github.com/MinecraftTorch/TorchDonation/issues)에 새로운 issue를 적어주세요. 단 이 가이드에서 나온 내용에 대한 중복된 내용은 대답을 받지 못할 수도 있습니다.