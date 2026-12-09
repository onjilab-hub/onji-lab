---
summary: 사진 여러 장을 넣고 프롬프트 하나만 붙여 넣으면, 사진 속 사진으로 계속 이어지는 인피니트 줌 영상이 MP4로 나와요.
tools: Claude (무료 계정 가능)
---
<callout>
<b>사진 첨부 (5장 이상) → 아래 프롬프트 복사해서 붙여 넣기 → 완성된 MP4 받기</b>
</callout>

## 프롬프트

맨 윗줄 "영상 비율"만 원하는 비율로 바꿔서 보내면 돼요.

````txt
영상 비율: 가로 4:3
(바꾸고 싶으면 윗줄만 고쳐서 보내기. 고를 수 있는 것: 가로 4:3 / 가로 16:9 / 정사각 1:1 / 세로 4:5 / 세로 9:16)

첨부한 사진들로 "인피니트 줌" 영상(30fps, MP4)을 위에 적은 비율로 만들어 줘. 글씨·자막·음악 없이 사진만 이어지는 영상이야. 비율이 안 적혀 있으면 가로 4:3으로 해.

[영상 느낌]
- 지금 사진이 작은 액자(그림자 있음)로 줄어들면서 화면 모서리로 밀려나고, 그 뒤로 다음 사진이 확대된 상태에서 줌아웃되며 펼쳐진다. 이게 사진 수만큼 계속 이어진다.
- 화면이 매끄럽게 흐르지 않고 4~5프레임마다 한 번씩 툭툭 바뀌는 스톱모션 느낌(초당 약 7번).
- 바뀔 때마다 화면 전체가 살짝 꿈틀거린다: 위치가 조금씩 어긋나고, 작아지는 속도도 칸마다 조금씩 다르다(손으로 찍은 듯한 흔들림).
- 사진 1장당 약 1.9초(움직임 1.7초 + 다 펼쳐진 뒤 0.2초 멈춤). 첫 사진은 0.37초 정지 후 시작.

[순서]
- 사진은 내가 첨부한 순서대로 쓴다. 순서가 애매하면 파일 이름 순서로 하고 어떤 순서로 했는지 알려 줘.
- 휴대폰 사진 회전 정보(EXIF)를 반영하고, 고른 비율 화면을 꽉 채우도록 가운데 기준으로 자른다. 가로 비율인데 세로 사진이 섞여 있으면 잘리는 부분이 크다고 한 줄 알려 줘.

[만드는 방법] 아래 파이썬 코드를 그대로 실행해. 필요한 건 Pillow, numpy, ffmpeg. ffmpeg 명령이 없으면 `pip install imageio-ffmpeg` 후 `imageio_ffmpeg.get_ffmpeg_exe()` 경로를 FFMPEG에 넣어. 숫자표(S_V, B_V 등)는 레퍼런스 영상을 실측한 값이니 바꾸지 마.

```python
import sys, glob, shutil, subprocess, numpy as np
from PIL import Image, ImageDraw, ImageFilter, ImageEnhance, ImageOps

PHOTOS = []            # ← 첨부한 사진 경로를 순서대로 넣기
OUT = "infinite_zoom.mp4"
RATIO = "4:3"          # ← 맨 위에 적은 비율로 바꾸기
SIZES = {"4:3": (1440, 1080), "16:9": (1920, 1080), "1:1": (1080, 1080), "4:5": (1080, 1350), "9:16": (1080, 1920)}
FFMPEG = shutil.which("ffmpeg") or "ffmpeg"

W, H = SIZES[RATIO]; FPS = 30
FIRST_HOLD = 11                                   # 첫 사진 정지 프레임
SLOW = 1.3            # 느리게 배율(1=레퍼런스 속도, 1.5=1.5배 느리게, 2=두 배 느리게)
STEPS = []                                        # 화면은 계속 4~5프레임마다 바뀌고, 느릴수록 칸 수가 늘어남
while sum(STEPS) < round(40 * SLOW): STEPS.append([4, 4, 5][len(STEPS) % 3])
HOLD_END = 6          # 다음 사진이 다 펼쳐진 뒤 멈추는 프레임(0.2초)
S_T = [0, .13, .27, .40, .55, .70, .87, 1.05, 1.33]   # 이전 사진(작은 액자) 크기 변화
S_V = [.88, .70, .52, .40, .30, .24, .20, .17, .15]
B_T = [0, .13, .27, .43, .57, .73, .87, 1.03, 1.17, 1.33]  # 다음 사진(배경)이 보이는 창 크기, 1=전체
B_V = [.40, .42, .45, .50, .60, .72, .84, .94, 1.0, 1.0]
CORNERS = [(.76, .24), (.24, .80), (.76, .80), (.24, .24)]  # 작은 액자가 가는 모서리(번갈아)
WOBBLE = 1.0           # 꿈틀거림 세기(0=없음, 1=레퍼런스, 2=두 배)
rng = np.random.default_rng(7)

def fit(p):
    im = ImageOps.exif_transpose(Image.open(p)).convert("RGB")
    r = max(W / im.width, H / im.height)
    im = im.resize((round(im.width * r), round(im.height * r)), Image.LANCZOS)
    x, y = (im.width - W) // 2, (im.height - H) // 2
    return im.crop((x, y, x + W, y + H))

def paste_inset(canvas, img, cx, cy, s):
    w, h = round(W * s), round(H * s); x, y = round(cx * W - w / 2), round(cy * H - h / 2)
    pad = max(6, int(w * 0.05))
    sh = Image.new("L", (w + pad * 4, h + pad * 4), 0)
    ImageDraw.Draw(sh).rectangle((pad * 2, pad * 2 + pad // 2, pad * 2 + w, pad * 2 + h + pad // 2), fill=170)
    sh = sh.filter(ImageFilter.GaussianBlur(pad * 0.8))
    canvas.paste(Image.new("RGB", sh.size, (0, 0, 0)), (x - pad * 2, y - pad * 2), sh)
    canvas.paste(img.resize((w, h), Image.LANCZOS), (x, y))

photos = [fit(p) for p in PHOTOS]
ff = subprocess.Popen([FFMPEG, "-v", "error", "-y", "-f", "rawvideo", "-pix_fmt", "rgb24", "-s", f"{W}x{H}",
    "-r", str(FPS), "-i", "-", "-c:v", "libx264", "-crf", "18", "-pix_fmt", "yuv420p", "-movflags", "+faststart", OUT],
    stdin=subprocess.PIPE)
def out(im, n):
    b = im.tobytes()
    for _ in range(n): ff.stdin.write(b)

prev = photos[0]; out(prev, FIRST_HOLD)
for k in range(1, len(photos)):
    tx, ty = CORNERS[(k - 1) % len(CORNERS)]
    t = 0.0
    for i, n in enumerate(STEPS):
        tj = t / SLOW if i == 0 else min(t / SLOW + rng.uniform(-.04, .04) * WOBBLE, S_T[-1])   # 칸마다 속도 조금씩 다르게
        s = np.interp(tj, S_T, S_V); p = (S_V[0] - s) / (S_V[0] - S_V[-1])
        cx, cy = .5 + (tx - .5) * p, .5 + (ty - .5) * p          # 가운데 → 모서리
        z = np.interp(tj, B_T, B_V); q = (z - B_V[0]) / (1 - B_V[0])
        bx, by = tx + (.5 - tx) * q, ty + (.5 - ty) * q          # 배경: 모서리 쪽 확대 → 가운데 전체
        bx = min(max(bx, z / 2), 1 - z / 2); by = min(max(by, z / 2), 1 - z / 2)
        bg = photos[k].transform((W, H), Image.EXTENT,
            ((bx - z / 2) * W, (by - z / 2) * H, (bx + z / 2) * W, (by + z / 2) * H), Image.BICUBIC)
        if i == 0: bg = ImageEnhance.Brightness(bg).enhance(0.35)   # 첫 칸은 배경을 어둡게
        paste_inset(bg, prev, cx, cy, s)
        if WOBBLE and i < len(STEPS) - 1:     # 화면 전체를 살짝 확대해서 위치를 어긋나게(꿈틀). 마지막 칸은 원래대로
            g = 1 + rng.uniform(.03, .06) * WOBBLE
            ox = rng.uniform(-1, 1) * (g - 1) / 2; oy = rng.uniform(-1, 1) * (g - 1) / 2
            x0, y0 = (.5 - .5 / g + ox / g) * W, (.5 - .5 / g + oy / g) * H
            shown = bg.transform((W, H), Image.EXTENT, (x0, y0, x0 + W / g, y0 + H / g), Image.BICUBIC)
        else:
            shown = bg
        out(shown, n + (HOLD_END if i == len(STEPS) - 1 else 0))
        t += n / FPS
    prev = bg                     # 마지막 화면 전체(작은 액자 포함)가 다음 차례의 작은 액자가 됨
ff.stdin.close(); ff.wait()
print("완료:", OUT)
```

[끝나면]
- 만든 MP4 파일을 내가 내려받을 수 있게 줘.
- 영상 길이(초)와 사용한 사진 순서를 한 줄로 알려 줘.
- 내가 "더 천천히", "작은 사진 더 크게" 같은 걸 요청하면: 천천히는 SLOW를 키우고(예: 2), 작은 사진 크기는 S_V 마지막 값들(.20, .17, .15)을 키워서 다시 만들어 줘.
````

## 혹시 안 되는 경우

- 영상 대신 코드만 보여 주거나 파일이 안 나오면: 설정 > 기능에서 "코드 실행 및 파일 생성"을 켜고 다시 보내 주세요.
- 중간에 멈추면: 사진 수를 줄여서 다시 보내 주세요.
