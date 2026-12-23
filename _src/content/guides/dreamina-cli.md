---
summary: 클로드에 드리미나를 연결하고, 채팅 한 번으로 룩북 영상 10개를 만드는 방법이에요. 릴스에 나온 순서 그대로 따라 하면 돼요.
tools: Claude 데스크톱 앱, Dreamina CLI (Seedance 2.6)
---
<callout>
<b>한 번 연결해 두면 이렇게 써요</b>

소스 폴더를 고르고 영상을 만들어 달라고 말해요. 기획, 프롬프트, 생성은 Claude가 하고 나는 <b>승인만</b> 하면 돼요.

👉 [드리미나 바로가기](https://dreamina.capcut.com/sv2/ZSGtLbuHb/)
</callout>

<link rel="stylesheet" href="@/guide.css">

<figure class="gvid wide"><img src="@/top.webp" alt="같은 모델이 다른 옷을 입고 파리에서 찍은 듯한 룩북 영상 10개" loading="lazy" style="border-radius:0;background:none"><figcaption>모델은 그대로, 의상만 바꿔서 만든 영상 10개 (Seedance 2.6)</figcaption></figure>

## 🎁 드리미나 혜택

- 위 링크로 드리미나 웹에 가입하거나 로그인하면, 유료 멤버십 없이도 <b>Seedance 2.0 영상을 최대 10번 무료</b>로 만들 수 있어요.
- 유료 회원은 Claude에서 Dreamina CLI를 이용하면 <b>Seedance 2.5 영상(편당 5초, 720p)을 5개 더 무료</b>로 만들 수 있어요.

## ✅ 시작 전에

- Claude 데스크톱 앱과 Claude 유료 구독 ([앱 받기](https://claude.com/download))
- 드리미나 계정
- 드리미나 크레딧. 이 가이드처럼 Seedance 2.6으로 만들 때 필요해요.

## STEP 1. 클로드와 드리미나 연결하기

처음 한 번만 하면 돼요.

1. 드리미나 웹 왼쪽 메뉴에서 <b>MCP & CLI</b>를 눌러요.
    <span class="shots"><img src="@/s1-menu.png" alt="드리미나 왼쪽 메뉴 맨 아래의 MCP & CLI" loading="lazy" style="max-width:240px"></span>
2. 'Claude Code에 붙여넣기' 옆의 <b>복사</b>를 눌러요.
    <span class="shots"><img src="@/s1-copy.png" alt="Claude Code에 붙여넣기 칸의 복사 버튼" loading="lazy"></span>
3. Claude 앱 <b>Code</b> 탭에서 새 채팅을 열고, 붙여 넣어 보내요.
    <span class="shots"><img src="@/s1-paste.png" alt="복사한 명령어를 Claude 채팅창에 붙여 넣은 화면" loading="lazy"></span>
4. Claude가 설치해도 되는지 물으면 허용해요.
5. 브라우저에 로그인 창이 뜨면 드리미나 계정으로 로그인하고 권한을 승인해요.

<toggle>
복사 버튼이 안 보이면 이걸 붙여 넣어요

```
내 운영 체제에 맞는 명령어로 Dreamina CLI와 스킬을 설치하세요:
macOS / Linux: curl -fsSL https://dreamina.capcut.com/canvas-cli/install.sh | bash
Windows PowerShell: irm https://dreamina.capcut.com/canvas-cli/install.ps1 | iex
Windows CMD: curl.exe -fsSLO https://dreamina.capcut.com/canvas-cli/install.bat && install.bat
설치한 후 스킬을 읽고 확인, 로그인, 권한 부여를 진행하도록 안내해 주세요
```

💡 명령어는 바뀔 수 있으니 드리미나 화면에서 복사하는 걸 추천해요.
</toggle>

## STEP 2. 소스 폴더 만들기

영상에 쓸 소스를 한 폴더에 모두 넣어요.

| 넣을 것 | 역할 |
| --- | --- |
| 레퍼런스 영상 | 원하는 장소와 분위기 |
| 모델 캐릭터 시트 | 앞모습, 뒷모습, 얼굴을 한 장에 모은 이미지 |
| 의상 이미지 | 영상 하나에 한 벌씩 |

<figure><img src="@/s2-folder.jpg" alt="레퍼런스 영상, 모델 캐릭터 시트, 의상 이미지 10벌이 들어 있는 소스 폴더" loading="lazy"><figcaption>영상 10개를 만들 때의 소스 폴더 (예시)</figcaption></figure>

💡 파일 이름을 `모델`, `의상01`, `의상02`처럼 지으면 나중에 고칠 영상을 말하기 쉬워요.

## STEP 3. 클로드에게 작업 시키기

1. <b>Code</b> 탭에서 새 채팅을 열고, 입력창 아래에서 소스 폴더를 골라요.
2. 아래 문장을 보내요. <b>[대괄호]만 내 걸로</b> 바꾸고 대괄호는 지워요.

📋 영상을 맡길 때 보내는 문장

```
이 폴더의 소스로 드리미나 CLI 써서 [파리 룩북] 영상 [10]개 만들어줘.
같은 모델에 의상만 바꾸고 장소는 레퍼런스 느낌으로, 세로 영상으로.
영상 모델은 Seedance 2.6으로 하고, 2.6을 못 쓰면 다른 모델로 바꾸지 말고 먼저 알려줘.
길이와 화질은 만들기 전에 나한테 물어보고, 크레딧 쓰기 전에도 물어봐.
```

<figure><img src="@/s3-request.png" alt="Claude 채팅창에 룩북 영상 10개를 요청한 화면" loading="lazy"><figcaption>입력창 아래에 내 소스 폴더 이름이 보이면 돼요. (화면은 예시)</figcaption></figure>

3. Claude가 길이와 화질을 물으면 원하는 걸 골라요.
    <span class="shots"><img src="@/s3-ask.png" alt="Claude가 영상 화질을 묻는 화면" loading="lazy" style="max-width:min(100%,460px)"></span>
4. 쓸 크레딧을 확인하고 승인해요.
    <span class="shots"><img src="@/s3-approve.png" alt="Claude가 크레딧을 알려 주고 생성해도 되는지 묻는 화면" loading="lazy" style="max-width:min(100%,460px)"></span>
    <span class="shotnote">하나를 먼저 만들어 확인한 뒤, 나머지 9개를 승인하는 화면이에요. (예시)</span>
5. 드리미나 캔버스에 영상이 모두 모이면 끝이에요.

<figure><img src="@/s3-canvas.jpg" alt="드리미나 캔버스에 완성된 룩북 영상 10개" loading="lazy"><figcaption>드리미나 캔버스에 모인 영상 10개</figcaption></figure>

💡 크레딧을 아끼려면 위 문장 끝에 `하나만 먼저 만들어서 보여줘.`를 붙여요. 마음에 들 때 나머지를 만들면 돼요.

## 막혔을 때

| 이럴 때 | 보낼 문장 (예시) |
| --- | --- |
| 설치가 안 돼요 | 드리미나 CLI 설치가 왜 안 됐는지 쉬운 말로 알려주고 다시 해줘. |
| 로그인이 안 돼요 | 드리미나 로그인부터 다시 안내해줘. |
| 영상이 안 나와요 | 드리미나 작업 상태를 확인하고, 다 된 영상부터 보여줘. |
| 하나만 고치고 싶어요 | 룩03만 다시 만들어줘. 걷는 속도를 더 느리게. |
| 옷이 사진과 달라요 | 룩05 옷이 의상05 이미지와 달라. 색이랑 소재를 맞춰서 다시 만들어줘. |

👉 [드리미나 바로가기](https://dreamina.capcut.com/sv2/ZSGtLbuHb/)
