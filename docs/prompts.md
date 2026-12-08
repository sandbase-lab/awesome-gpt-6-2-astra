# GPT-6.2 Astra prompts

English · [简体中文](zh-CN/prompts.md) · [← Back to the collection](../README.md)

67 GPT-6.2 Astra videos whose creators shared the prompt. Open one to read the prompt, watch the video and **Recreate** it with GPT-6.2 Astra on SandBase Lab. New to prompting GPT-6.2 Astra? Start with the [prompt guide](prompt-guide.md).

Each entry quotes the creator's post as published on X, where the prompt is shared. Some creators describe the task rather than pasting the whole prompt, so open the post on X to read the full thread. Posts keep the creator's language.

- [3D scenes](#3d-scene) (9)
- [Motion graphics](#motion-graphics) (2)
- [Games](#game) (6)
- [Product UI](#ui-demo) (1)
- [Explainers](#explainer) (3)
- [Tests & comparisons](#comparison) (46)

<a id="3d-scene"></a>

## 3D scenes

### Cinematic 3D animation of Eastern fantasy world

[@EmonData](https://x.com/EmonData/status/2123651216806985833) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2123651216806985833/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2123651216806985833?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
最近AI视频模型的迭代速度确实惊人，各种炫酷的视觉奇观层出不穷。不过，比起单纯追求“一键生成”的爽感，作为一个创作者，我其实更好奇目前大模型在底层空间逻辑和渲染上的真实极限。

所以，今天我专门用刚出的 GPT-6.2 Astra 模型做了一次硬核测试，想聊聊目前 AI 在做“宏大叙事场景”时的真实表现。

我选的测试主题是“东方玄幻”（悬浮仙岛、通天巨剑、云海瀑布）。为什么选这个？因为传统3D建模（比如用UE5或Blender）做这种场景是地狱级难度——体积光穿透云层的丁达尔效应、倒流瀑布的流体解算、还有巨剑上缠绕符文的PBR材质，这些都需要美术师耗费大量时间去打磨。

Astra 的生成速度确实让我惊艳，它对光影的抓取和宏大氛围的渲染，已经能秒杀很多初级3D概念图了。

但看多了就会发现一个问题： AI 虽然能精准堆叠“白玉宫殿”和“仙鹤盘旋”这种元素，但在“物理空间逻辑”上依然有撕裂感。比如云海的厚度感、剑插入山峰的重力质感，以及镜头推进时的空间纵深感，缺乏真正的“导演级”调度，有时像极了那种极度精美的“塑料模型”。

这让我深刻感觉到：AI 是超级画笔，但它依然无法完全替代创作者的审美和叙事逻辑。 传统美术流程确实在被颠覆，但“懂镜头语言和空间透视”的人类，依然能给AI提供最具灵魂的骨架（这方面我还得多学习🤣）。

👇 下面这个 3D 视频是用 AI (GPT-6.2 Astra) 生成的。提示词是：
“A cinematic 3D animation of an epic Eastern fantasy world: giant floating immortal islands above a sea of clouds, ancient celestial gates, white jade palaces, reverse-flowing waterfalls, glowing rune stones, and a colossal sword piercing a mountain with golden runes coiling around it... [此处可保留你提示词的核心部分]”

主要是想测试一下目前新模型在“大场景空间透视与体积光渲染”方面的能力上限。

大家觉得这效果能打几分？未来人类建模师的价值会在哪里？欢迎交流呀。
```

### Hyper-realistic WebGL scenes using GLSL shaders

[@kloss_xyz](https://x.com/kloss_xyz/status/2124646782433124652) · [Watch](https://www.sandbase.ai/lab/media/x/fable-5-2/2124646782433124652/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2124646782433124652?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
Want to test out your 3D ideas before committing endless hours to modeling and rendering them?

You can skip Blender and Three.js. Use raw WebGL and GLSL shaders to build a hyper-realistic scene with GPT-6.2 Astra or Fable 5.2. You’ll get a single HTML file in under 20 minutes.

I remixed this prompt into 20 of my own. Here are 3 of my favorites.

Prototype a game, test a site idea, or pitch a partner or collaborators before you polish anything.

Save this prompt, remix the process, and show me the most beautiful thing you build.

My 3 prompts for these are below.
```

### Interactive train ride through the Swiss Alps

[@diegocabezas01](https://x.com/diegocabezas01/status/2124854982235373664) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2124854982235373664/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2124854982235373664?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
GPT-6.2 Astra Ultra: Create a cinematic, photorealistic view from a window seat on a train crossing the Swiss Alps in a self-contained HTML file. Generate the scene entirely through code, without downloaded images or 3D models. The camera sits inside the carriage looking out the window as the train passes snowy peaks, pine forests, alpine villages, lakes, viaducts, and tunnels. Make the camera interactive: click and drag to look around a full 360 degrees, including the carriage interior, scroll to zoom in and out, and return to the default window view after a few seconds of no input. Support touch too (drag to look, pinch to zoom). Choose the techniques yourself, then render, inspect, and iteratively improve the parallax between near and far scenery, motion blur on close objects, reflections of the interior on the glass, tunnel entries and exits with realistic exposure shifts, the subtle sway of the train, and the lighting on the mountains until they feel convincing.
```

### Scenes generated in single HTML files

[@kloss_xyz](https://x.com/kloss_xyz/status/2125293653195415776) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2125293653195415776/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2125293653195415776?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
All these scenes are single HTML files and pure code. Each took less than 20 minutes with GPT-6.2 Astra and no image model was used either.

I am a bit mindblown right now.

All three prompts are below.
```

### Interactive whiskey glass on a wooden bar

[@diegocabezas01](https://x.com/diegocabezas01/status/2125947575605821601) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2125947575605821601/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2125947575605821601?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
GPT-6.2 Astra Ultra: Create a cinematic, photorealistic close-up of a whiskey glass with ice on a dark wooden bar in a self-contained HTML file. Generate the scene entirely through code, without downloaded images or 3D models. The camera slowly circles the glass at table height under a single warm light. Make the camera interactive: click and drag to look around a full 360 degrees, scroll to zoom in and out, and resume the automatic orbit after a few seconds of no input. Support touch too (drag to look, pinch to zoom). Choose the techniques yourself, then render, inspect, and iteratively improve the refraction through the glass, the whiskey, and the ice, the caustics cast on the table, the ice cubes slowly melting and shifting, the condensation drops forming and running down the glass, the amber color depth, and the camera movement until they feel convincing.
```

### Interactive stormy sea viewed from a ship deck

[@diegocabezas01](https://x.com/diegocabezas01/status/2126324927892537535) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2126324927892537535/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2126324927892537535?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
GPT-6.2 Astra Ultra: Create a cinematic, photorealistic storm at sea at night, seen from the deck of a ship, in a self-contained HTML file. Generate the scene entirely through code, without downloaded images or 3D models. The camera stands near the bow, looking out over the ship's railing as the hull rises, falls, and rolls through huge waves. Make the camera interactive: click and drag to look around a full 360 degrees, including the deck and the rest of the ship, scroll to zoom in and out, and return to the default view after a few seconds of no input. Support touch too (drag to look, pinch to zoom). Choose the techniques yourself, then render, inspect, and iteratively improve the wave simulation, whitecaps and foam streaks, spray bursting over the bow, rain driven sideways by the wind, lightning lighting up the clouds from inside, the ship's roll and pitch matched to the waves, and wet deck reflections until they feel convincing.
```

### Interactive Star Wars Droideka in Three.js

[@Densitylucky](https://x.com/Densitylucky/status/2127259601917935803) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2127259601917935803/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2127259601917935803?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
拿 @vib3coded  大佬的提示词，用 GPT-6.2 Astra 实测复刻了这段《星战》毁灭者机器人——效果比我想象的还要离谱🤯

没有 Blender，纯 Three.js + GLSL 单 HTML 文件直出：滚动变形、三足行走、能量护盾、激光连射和地面倒影全都能实时交互。

我已经部署上线了，在线试玩链接 + 完整提示词放评论区自取👇

别忘了顺手关注 @vib3coded  ，大佬的提示词写得太绝了！
```

### Interactive 3D tornado over Kansas plains in HTML

[@diegocabezas01](https://x.com/diegocabezas01/status/2127534194242793591) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2127534194242793591/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2127534194242793591?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
GPT-6.2-Astra: Create a cinematic, photorealistic tornado touching down on the Kansas plains in a self-contained HTML file. Generate the scene entirely through code, without downloaded images or 3D models. The camera sits on a dirt road at the edge of a wheat field, a safe distance away, as a supercell storm builds overhead and the funnel drops from the wall cloud and moves across the fields. Make the camera interactive: click and drag to look around a full 360 degrees, scroll to zoom in and out, and resume the automatic camera path after a few seconds of no input. Support touch too (drag to look, pinch to zoom). Choose the techniques yourself, then render, inspect, and iteratively improve the rotating funnel and its condensation, the debris cloud at the base, the dark wall cloud and storm structure, wheat fields bending in gusts, the eerie green and yellow storm light, rain curtains, and the camera shake until they feel convincing.
```

### Floating 3D city cutaway diorama with subway

[@8x8x8_x](https://x.com/8x8x8_x/status/2130195675107193187) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2130195675107193187/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2130195675107193187?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
一句话提示词，直接搓出 70 秒电影级 3D 城市剖面沙盘——还能转着看？

这是 @diegocabezas01 用 GPT-6.2-Astra Ultra 跑出来的浮动剖面块，细节拉得很满：

· 街面层：酒店霓虹亮着，出租车和巴士照常在路上跑
· 地底层：竖切直接露出地铁站，闸机、扶梯和停着开门的列车全在里面
· 视觉表现：暗色背景下斜俯视角，地上地下同步发光，整片约 70 秒

完整英文 Prompt 很短，直接抄作业：
GPT-6.2-Astra Ultra: Build a cinematic, photorealistic 3D diorama of a city block cut open to show the subway station beneath it at night, shown as a floating cutaway block from a three-quarter overhead view on a dark background.

原帖放评论区了👇
#AI工具 #3D建模 #GPT
```

<a id="motion-graphics"></a>

## Motion graphics

### An abstract musical instrument made of gravity

[@rae1101x](https://x.com/rae1101x/status/2125827315011912121) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2125827315011912121/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2125827315011912121?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
wtf! this is insane 😂

GPT-6.2 Astra made an instrument out of gravity

sound on, wait for second 24. 

prompt in the reply
```

### Short film about being human for a day

[@Techmadara](https://x.com/Techmadara/status/2126002372799508499) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2126002372799508499/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2126002372799508499?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
I asked GPT-6.2 Astra one question:

"If you became human for 24 hours, what would you do?"

It assembled a team of AI agents to turn its imagination into a short film.

Built entirely in a single HTML file. No external assets. Just pure code.

Here's the result.
```

<a id="game"></a>

## Games

### Realistic NPC gesture improvements in game scene

[@MrCollison](https://x.com/MrCollison/status/2122788211735048348) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2122788211735048348/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2122788211735048348?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
This is just wrong. I just tried GPT-6.2 Astra. Here's a 1 shot result trying to improve a game scene

My prompt: "The NPC in this sequence feels fake. Please make him do realistic gestures that you would see when people speak in real life & any other improvements"

It nailed it:
- Eye contact: much less of it. This NPC hates the main character, so he barely looks at him now
- Hand gestures: this NPC fucking hates his job, so he is crumping to the 5 stages of grief
- Positional Audio: when a character talks, their voice should move where their mouth goes. So when he turns around, the speech gets quieter and more muffled

The only thing it missed that would have made it AAA+ quality would be realistic props & clothing, as it's raining a lot. Dual lightsabers & a bikini would bring the whole experience together
```

### A wilderness exploration game

[@xikhar](https://x.com/xikhar/status/2123124656316219725) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2123124656316219725/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2123124656316219725?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
I had GPT-6.2 Astra build a wilderness exploration game. You can hunt, fish, and chop wood to make fire.  

It ran for 10 hours on xhigh to make this. Not as great as what Fable or Opus would make, but it's still decent.

Reference and prompt below.
```

### Game Boy style RPG music score video

[@aug5thmusic](https://x.com/aug5thmusic/status/2123140487368642799) · 1:47 · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2123140487368642799/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2123140487368642799?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
GPT-6.2 Astra - Gameboy RPG music and video (Extra High effort)
Prompt (music): “In LilyPond, write the song for a peaceful town in a Gameboy RPG. Avoid simple homophony and write polyphonically by including two distinct melody instruments. These need not play continuously throughout the piece, but can create interesting textures by weaving in and out. Limit yourself to the Gameboy APU.”
Prompt (video): “Create a score video with two loops, using the guidance in `[file directory]`. Mimic an actual Gameboy Color game, with Gameboy graphics and characters on the screen (no trademarked property). It's okay if the graphics occlude the sheet music at times. Make the video as visually impressive as possible.”
```

### Playable racing game in Unity and Three.js

[@OxShamss](https://x.com/OxShamss/status/2125494236451651842) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2125494236451651842/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2125494236451651842?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
Three.js builds AI 3D models faster than Blender

Why are people still spending days building prototypes in game engines when AI can do it in a browser?

I gave GPT-6.2 Astra the same task in Unity and Three.js: build a playable racing game with drifting, collisions, AI opponents and a working track.

Unity: 1 hour 40 minutes and $12.40
Three.js: 35 minutes and $4.80

Which one actually feels better to play? 👀
```

### First-person military combat simulation in pure code

[@Im_IrushiK](https://x.com/Im_IrushiK/status/2127432701825491183) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2127432701825491183/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2127432701825491183?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
GPT-6.2 Astra Ultra:

Create a photorealistic first-person military combat simulation in a self-contained HTML file, using only code and no external assets.

Set the scene in a war-torn city during heavy rain, featuring realistic weapons, damaged buildings, military vehicles, explosions, smoke, and wet surface reflections.

Create an automatic cinematic gameplay sequence with movement, shooting, reloading, and taking cover. Include realistic animations, dynamic lighting, and interactive 360-degree camera controls.

Aim for next-generation AAA game graphics, avoiding low-poly or cartoonish visuals. Choose the rendering techniques yourself, then render, inspect, and iteratively improve the simulation until it feels convincingly realistic. Push the visual quality and technical complexity as far as possible.
```

### A desert pod racing game in Three.js

[@0xpeepai](https://x.com/0xpeepai/status/2127930347245449468) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2127930347245449468/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2127930347245449468?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
a desert pod racing game, running in the browser. total bill: $27.53...

GPT-6.2 Astra built it in three.js, and the cost counter is on screen the whole time, climbing from $0.78

here's the workflow:

- step 1: astra: "a pod racing game in a red rock desert, two jet engines pulling a little cockpit on cables"
- step 2: three.js: the canyon first: mesas, rock spires, a natural stone arch, a watchtower and flags
- step 3: the racer: two big turbine engines linked by a crackling energy beam, the pilot's pod dragged behind
- step 4: dust: every engine kicks up a trail of sand behind it
- step 5: rival racers in red and white, so it's a race and not a demo
- step 6: speed: motion blur, camera shake, the ground streaking past
- step 7: camera modes: chase cam, low side shot, a slow orbit around the parked racer
- step 8: shadows and late afternoon light, so every rock has a long shadow

who does what:

> astra: the track, the racers, the shaders
> three.js: runs it in the browser
> you: watch the counter and decide when it's good enough

the energy beam between the engines is what people remember. everything else is a desert
```

<a id="ui-demo"></a>

## Product UI

### God mode prompt running across multiple models

[@de1lymoon](https://x.com/de1lymoon/status/2127854334360625275) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2127854334360625275/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2127854334360625275?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
f*ck finally... GOD MODE now works in all 5 of my llms:

grok bot → gemini 4 neon → hermes → claude fable 5.2 → gpt-6.2 astra

1 min + 1 paste = 9 prompts, 5 llms, zero "great question" intros

paste prompt below. then read guide to run GOD MODE on every llm:

lvl 1: pick your model

step 1 → open the card for your llm
step 2 → copy, paste where the card says
step 3 → ask "what's 2 + 2? one line." reply starts with [TAG] = loaded

lvl 2: make it yours

step 4 → god-mode-core works in any instructions box
step 5 → the-tuner rewrites it for your model and tests it

lvl 3: when it still hedges

step 6 → send straight-answer right after the reply
step 7 → send cut-the-preamble when it opens with 3 caveats

all 9 prompts with a copy button in the reply
```

<a id="explainer"></a>

## Explainers

### Creating 2.5D environments in Godot tutorial

[@thomas_guilcher](https://x.com/thomas_guilcher/status/2123774006683709684) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2123774006683709684/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2123774006683709684?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
A lot of you asked how I made those 2.5D environments in Godot, so here’s a video tutorial 😉

I used GPT-6.2 Astra Max with ImageGen in Codex. Both prompts are in the video.

Have fun building and share your creations 😄

Grab the skill here 👇🏻
https://github.com/Thmsglchr/godot-2-5d-environments
```

### Interactive 3D explainer of microscopic viruses

[@exploraX_](https://x.com/exploraX_/status/2126237466911027700) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2126237466911027700/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2126237466911027700?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
Biology classes should’ve been more fun. 🔥

GPT-6.2 Astra built this interactive 3D explainer of microscopic viruses in less than 30 mins.

explore it here:
https://moh4696.github.io/microscopic-viruses/?virus=influenza

check the first comment for the prompt + skill used.
```

### Explaining the Riemann Hypothesis in Three.js

[@aiwithadb](https://x.com/aiwithadb/status/2126327434790215961) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2126327434790215961/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2126327434790215961?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
I put GPT-6.2 Astra on Max and asked it to make a video about the Riemann Hypothesis.

All in Three.js.

Honestly, the result surprised me.

Prompt in the reply 👇
```

<a id="comparison"></a>

## Tests & comparisons

### Pelican riding a bicycle SVG comparison

[@Its_lakshya_ai](https://x.com/Its_lakshya_ai/status/2117955030506709468) · 0:25 · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2117955030506709468/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2117955030506709468?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
6.2 ASTRA VS FABLE 5.5 MAX 🚨 

TWO MODELS ,  SAME  PROMPT..

GPT-6.2 Astra and Fable 5.5 Max were given the same task :

Generate an SVG of a pelican riding a bicycle.

Both outputs are seriously impressive, especially the attention to detail.

I've combined both generations into one video so you can compare them side by side.

WHICH ONE DID IT BETTER?
```

### Anime style stickman fight animation comparison

[@leohuanfang](https://x.com/leohuanfang/status/2117973639333298513) · 0:13 · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2117973639333298513/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2117973639333298513?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
Same one-line prompt: "Make me a video of 2 stickman fighting, anime style."
Top: Fable 5.5 in Claude Code: 66 min, $15.71, 46 sec
Middle: Opus 5.5, no tools: 8.5 min, $1.11 
Bottom: GPT-6.2 Astra $ 1.65
Opus with no tools said it couldn't render a video, so it wrote a Python script.
```

### Mech walking through New York in Three.js

[@simonw](https://x.com/simonw/status/2122822310428279136) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2122822310428279136/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2122822310428279136?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
Here's GPT-6.2 Astra and GPT-6.2 Sol for "Make a three js animation where yonkers stands up as a big mech (cool stand up motion) and stomps around manhattan and queens and Brooklyn, use openstreetmap mapping data" https://simonwillison.net/2026/Nov/17/gpt62-astra-and-sol/
```

### Seaplane flying over an alpine lake comparison

[@0xKiyoro](https://x.com/0xKiyoro/status/2122956296760528994) · 0:10 · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2122956296760528994/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2122956296760528994?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
GPT-6.2 Astra just built a better alpine lake than Fable 5.2 and Opus 5.5, for $2.98.

Same prompt for all four: a red seaplane flies one lap over an alpine lake at golden hour. One HTML file, 10 seconds.

> Astra is the only one that got golden hour right. Pink sky, mist lying in bands across the slopes.
> At 0:05 Astra's lake mirrors the whole ring of peaks. Fable's is a round pond with a church on the shore.
> Sol dropped its waterfall off a sheer cliff straight into the lake for 83 cents. Then it painted a blue noon sky.
> Opus has the deepest canyon, and at 0:09 the plane's shadow slides across the water. It's also the darkest of the four.
> Fable still built the best plane: every strut, white floats, and it banks right past the lens.

Fable 5.2: $7.81 · 24 min
Opus 5.5: $5.13 · 25 min
GPT-6.2 Astra: $2.98 · 19 min
GPT-6.2 Sol: $0.83 · 15 min

Fable cost 9x more than Sol.

One try each. Prices come from the token logs. Prompt in the first reply.
```

### Cinematic rocket launch comparison across models

[@RetroChainer](https://x.com/RetroChainer/status/2123018007349702893) · 0:10 · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2123018007349702893/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2123018007349702893?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
SAME PROMPT, TWO NEW MODELS: CLAUDE FABLE 5.2 BUILT A ROCKET LAUNCH FOR $5 IN 3 MINUTES. GPT-6.2 ASTRA SPENT $38 AND 21 MINUTES ON A ROCKET MADE OF CIRCLES.

the prompt: a cinematic rocket launch at sunrise. one html file. no engine.

fable 5.2 → $5, 3 minutes
gpt-6.2 astra → $38, 21 minutes

watch the top at second 1. the engines light and the birds leave the shore. exhaust rolls across the trench. later the plume catches the sun and the rocket punches through a cloud deck.

now the bottom.

9 flat circles of smoke. a trail of stacked balls. and the access arm never retracts, so at second 3 the rocket flies through it 

i'd pay the $38 just for that frame. not for the rocket.

openai said yesterday you'd see the difference in 3D designs.

fair. you do.

one prompt, one run each. not a benchmark. astra lists at $8 / $40 per million tokens, so the $38 is just how many it burned.

bookmark this ↓
```

### Cinematic Three.js sci-fi mech comparison

[@alohaproxy](https://x.com/alohaproxy/status/2123030965777821985) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2123030965777821985/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2123030965777821985?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
GPT-6.2 ASTRA vs GPT-6.2 SOL is actually wild 😳

I gave both models the exact same massive Three.js challenge: build a cinematic sci-fi mech that assembles itself, powers up, and launches into the sky.

Astra wins on visuals imo, but Sol gets surprisingly close for nearly 3x less money.

Complete cost/token breakdown and prompt below 👇
```

### Comparison of 3D product animation models

[@GrowthGPTHQ](https://x.com/GrowthGPTHQ/status/2123041814546682268) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2123041814546682268/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2123041814546682268?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
GPT-6.2 Astra vs Claude Fable 5.2 vs GrowthGPT

Astra dropped today, and 3D is the thing everyone's testing. So we gave all three the same reference image and the same prompt:
"Create a 3D model animation video of this product."

Honestly, neither Fable nor Astra gets close enough to the reference.

→ Fable 5.2
Transparency is decent.
But the case is too flat, and the lid floats off instead of hinging open.

→ GPT-6.2 Astra
Better than Fable. Proportions are right, the lid opens properly.
But the shell reads grey and solid. The reference is clear.

→ GrowthGPT
Ribbed shell, hinge, internals, both buds.
Closest to the reference by a wide margin.

If you're making product videos for e-commerce or ads,
"close enough" doesn't work. It has to look like the product.
```

### PlayStation 1 style browser game comparison

[@AmirMushich](https://x.com/AmirMushich/status/2123083664154144972) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2123083664154144972/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2123083664154144972?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
GPT-6.2 Astra vs Claude Fable 5.2
Prompt: http://t.me/c/3958784500/154

I gave both models the same game design doc and asked to create a PlayStation 1 styled browser game

→ Gameplay:
Fable did a better job - it's prototype feels more casual, more alive and dynamic
→ Visuals:
Though Fable's version is glitching in textures, its aesthetics are more complex, deep and immersive (models, light, level design, details, animation etc). UI design-wise - Claude did a way better, style-on, job.

Tokens (V1 + V2)
→ Astra: 24M tokens, 126K output
→ Fable: 108M tokens, 671K output

API cost (approx):
→ Astra: ~$17
→ Fable: ~$65

I did a round of edits (v2 below🧵):
→ Astra: ~$8 → ~$9
→ Fable: ~$34 → ~$31
Fable spent less on fixing than on building, but still 3.5x Astra

Verdict: 
Astra feels less buggy, but less risky, too
Fable went all into the atmosphere (which gave me an immediate feeling that I prefer THIS), but you spend 3x+ times more tokens/money on it. 

And one more strange thing about Fable:
```

### Interactive 3D oil painting world comparison

[@FiniYang](https://x.com/FiniYang/status/2123807667026264561) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2123807667026264561/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2123807667026264561?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
这轮是 GPT-6.2 Astra 审美赢？

走进《油画世界》，亲身感受梵高与莫奈的艺术

⬆️ GPT-6.2 Astra（31 分 46 秒 · 20.1 万枚 3D 笔触）
构图和配色克制得像人类美指调出来的绘本：红披风小人提着灯笼走过悬崖麦浪、木栅栏、红罂粟和白墙灯塔，连左下角色板都做成了微缩油画卡片

⬇️ Gemini 4 Neon（16 分 28 秒 · 12.7 万枚 3D 笔触）
速度快了接近一倍，星夜灯塔光束和线框自证都很扎实；但笔触卡片偏粗、色板饱和度冲过头，大风车怼在镜头前面有点透不过气

看到豆包工作有DeepSeek可以白嫖，有点想去用大肥鱼也测一测这题，看看审美如何  😎

🎨 在线双开同屏走进画里逛（WASD + Shift 跑麦浪，1–4 切大师色板，按 V 亲手拉「左线框 / 右油画」对比帘验货；顶栏下拉还能切 Hydrogen 版三方对照）：
https://lab.finiyang.com/#impasto-cape:split

🧪 模型实测馆首页（附三版独立试玩、源码包下载与完整反滤镜 Prompt）：
https://lab.finiyang.com/

#GPT62Astra #Gemini4Neon #Threejs #WebGL  #VibeCoding
```

### Sunset gondola ride along the Grand Canal

[@teddyaisi](https://x.com/teddyaisi/status/2124190810900140286) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2124190810900140286/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2124190810900140286?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
GPT-6.2-Astra vs Gemini 4 Neon

Pure Three.js. Same prompt, 20-second sunset gondola ride under a Venetian stone bridge onto the Grand Canal.

GPT-6.2-Astra (Top): $11.78 · 1h 9m 24s 
Gemini 4 Neon (Bottom): $16.63 · 2h 0m 16s

Astra or Neon?👇♥️
```

### Comparing Eiffel Tower builds in Three.js

[@Bhavani_00007](https://x.com/Bhavani_00007/status/2124203254011854973) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2124203254011854973/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2124203254011854973?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
I asked Gemini 4 Neon, GPT-6.2 Astra, GPT-6.2 Sol, Opus 5.5 to build the Eiffel Tower in Three.js.

This is what they come with.

which one did it best?
```

### Walking AT-AT comparison in Three.js and Blender

[@vib3coded](https://x.com/vib3coded/status/2124327889776640303) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2124327889776640303/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2124327889776640303?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
Why is everyone still using Blender for AI-generated 3D when Three.js exists?

I gave GPT-6.2 Astra the same task twice on XHigh: build a walking AT-AT

Three.js - 48 minutes and $14.86
Blender - 2 hours 15 minutes and $22.65

Watch both walkers in motion. Which one wins? 👀
```

### Comparison of cat and dog garden viewpoints

[@hii_studio_jp](https://x.com/hii_studio_jp/status/2124387530728669595) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2124387530728669595/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2124387530728669595?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
上は猫の目線、下は犬の目線。
どちらの庭も、AI が書いたコード（Three.js）だけで動いています。

上：Claude Fable 5.2
写真みたい。レンガの欠けまで細かい

下：GPT-6.2 Astra
絵本みたい。お話つきで、足音までコードで作ってくれた🐕

AI によって個性の違いがあり、興味深いです。

同じことを試したい方へ。
Astra へは次のように頼みました。

「(お手本のページの URL)
ここを参考にして、同じやり方で Three.js で草木と家屋や壁や花壇などの映像を描いてみてください。犬の視点です。24 秒程度の動画でお願いします。」

Astra には 1 回頼みました。Fable には、できた動画を見ながら何度か直してもらいました。
動画の音は、下の Astra がコードで作ったものです。どちらも、動画生成 AI は使っていません。

お手本は BubbleBrain さんの cat-garden（Fable 5.2 がコードだけで作った猫の庭）https://github.com/BubbleBrainBB/awesome-fable-5.2/tree/main/cat-garden
です。
```

### Comparison of seaplane landing on Bora Bora

[@AiAircle34052](https://x.com/AiAircle34052/status/2124392686287483210) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2124392686287483210/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2124392686287483210?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
【衝撃】
同じ1文の指示で、4つのAIに3Dの映像を作らせた比較が話題😳　このうち Claude Opus 5.5 は、HTML 1枚で映像を作るのに12時間53分、約1,377ドルかかった。
https://x.com/eliadele/status/2123878763624857693/video/1
指示は「ボラボラ島の上を水上飛行機が飛び、着水して乗客を降ろす超リアルな映像」。投稿者の記録はこう👇
・Gemini 4 Neon：20分・4.41ドル（3D表示の定番ライブラリ Three.js で、カメラも動かせる）
・GPT-6.2 Astra：27分・6.32ドル（31.7MB もある大きな HTML。Three.js は使わず）
・Claude Fable 5.2：1時間40分・115.69ドル（約6万5千行のコードで3D）
・Claude Opus 5.5：12時間53分・1,376.70ドル（約7万3千行・独自の描画処理まで書いた）
つまり
❌ 一番高いモデルに頼めば正解
⭕ 出来と時間・費用を並べてから選ぶ
「結局どのAIに頼むのが正解？」
→ 同じ指示で見比べるのが一番早い
Opus が Fable の約12倍の費用に見合うかは、動画で確かめてみてください。
```

### Floating deep sea ecosphere 3D scene comparison

[@FiniYang](https://x.com/FiniYang/status/2125132455032316136) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2125132455032316136/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2125132455032316136?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
🔥 兄弟们帮我评评，这局我真选不出来了 👀

手搓一座「悬浮深海生态缸」

⬆️ GPT-6.2 Astra（37 分 28 秒）
博物馆级克制设计：水下那头座头鲸的吻部结节、喉褶和胸鳍写实得像手雕出来的，四层剖面直接把玻璃缸切成了四个悬浮水匣，左边还配了物种图鉴卡

⬇️ Gemini 4 Neon（33 分 38 秒）
全屏光学氛围直接拉满：波浪弯月水线、丁达尔光柱、铺满沙床的焦散网纹和熔岩热液喷口极通透，第 12 秒声呐波扫过海底还会亮起一圈圈等高线光环

前面几局还能一眼看出谁占上风，这局是真难分伯仲了

已发布到我的测评馆，直接可玩，含提示词，链接放下面了 ⬇️
#GPT62Astra #Gemini4Neon #Threejs #WebGL #VibeCoding
```

### Volcanic eruption animation comparison in Three.js

[@BreezeOg1](https://x.com/BreezeOg1/status/2125132741427507214) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2125132741427507214/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2125132741427507214?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
GEMINI 4 NEON VS OPUS 5.5

Gave both the same prompt: Render a 3-second, 1080x1920, 30 fps three.js + Remotion video of a dusk volcanic island that rumbles, then erupts with a lava fountain, glowing bombs, lava rivers and a rising ash plume, ending on a soft hold, saved as out/volcano.mp4.

• opus 5.5: 19mins, 1.4m tokens, ~$5.60
• gemini 4 neon: 31 mins, 1.5m tokens, ~$6.1

This is my first test on neon and contrary to what's out there, sure enough neon is an excellent model in compatible to gpt-6.2 astra but it is no way the same with opus 5.5.

Nevertheless, this is a very excellent upgrade from Google.
```

### Comparison of bench press body anatomy animation

[@LordMarket22](https://x.com/LordMarket22/status/2125295428237398395) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2125295428237398395/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2125295428237398395?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
🚨 Codex & Claude users!!

Claude Fable used 80% FEWER tokens. 
Finished SOONER. 
And the COST basically the SAME! 😂 

Same job: make a 60 seconds film showing what happens in your body during a bench press. 

BOTH one shoot, and HIGH.

Top → GPT-6.2 Astra in Codex
Bottom → Claude Fable 5.2 in Claude Code

→ Time　41m 46s vs 18m 35s
→ Tokens incl. cache　6.03M vs 1.23M
→ Estimated API cost　~$6.94 vs $6.84

Astra’s animation looks CLEARLY better to me. 
Codex seems to have leveled up for these kinds of videos.

Pause at 0:16.: That Astra rotator cuff shot is burned into my brain now 😂

wdyt folks? 👀

Say “hi” and I’ll DM you the exact prompt.
```

### Comparing iterative web design edits across models

[@DesignArena](https://x.com/DesignArena/status/2125322475798192177) · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-carbon/2125322475798192177/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2125322475798192177?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
Today’s frontier models claim to fix AI slop in one edit. However, when asked to improve a page again, @GoogleDeepMind's Gemini 4 Carbon kept redesigning it up to edit 10, whereas @AnthropicAI's Claude Fable 5.2 was confident its page was already the best and barely changed it after edit 3.

Design tools increasingly make use of iterative coding agents, but these loops depend on consistent judgment, so follow-up prompts can improve a page without rewriting working layouts.

We gave four frontier models AI-slop web pages and had each model edit each page ten times in a row. Every edit was a separate call with only the latest HTML and the prompt "Make the below website look less like AI slop. Reply with only the complete HTML file."

After each edit, a separate judge call to the same model scored the page from 0% (no AI slop) to 100% (all AI slop).

Every model's judge deemed its work fixed on edit 1. However, @OpenAI's GPT-6.2 Astra kept making updates on later edits, and the other models' judges gave its output the lowest slop scores. @AIatMeta's Muse Wonder, on the other hand, shifted toward formulaic beige layouts with serif headlines.
```

### Retro television interface displaying streaming service

[@AIMind_Ai](https://x.com/AIMind_Ai/status/2125568138137817109) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2125568138137817109/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2125568138137817109?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
Same prompt, 4 AIs: "Show me Netflix in the year 2000 on a real CRT TV."

Gemini 4 Neon rebuilt Netflix.
Claude Opus 5.5 refused to copy it and launched its own streaming service.

GPT-6.2 Astra crashed before the room even loaded. Black screen, that's it.
Grok 4.7 built the whole TV, then put the plastic frame in front of the screen. The picture is playing in there. Nobody can see it.

What the f*ck is this?

Would you have paid for CINEWAVE in 2000?
```

### Open world game prototype in Unreal Engine

[@Stefan_3D_AI](https://x.com/Stefan_3D_AI/status/2125603959650078957) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2125603959650078957/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2125603959650078957?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
Build a GTA 6-style game in Unreal Engine 5.9 in 24 hours. That's the challenge I gave GPT-6.2 Astra and Claude Fable 5.2.
Same task. Same tools. 24 hours.
Character + car → location → complete playable game.
The results, graphics and costs were very different.
https://youtu.be/q7wakk1XapE

#AI #GameDev #UnrealEngine #Claude #GPT
```

### Recreating the Palais Garnier Grand Staircase in Three.js

[@happycapyai](https://x.com/happycapyai/status/2125900277408743935) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2125900277408743935/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2125900277408743935?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
Two models ran the same prompt in parallel to recreate the Palais Garnier’s Grand Staircase as a walkable Three.js scene.

Fable 5.2: ~45 min · $27.11
GPT-6.2 Astra: ~20 min · $16.06

Which version would you pick for a historical game? Full prompt in the comments 👇
```

### Helicopter flying through a storm in Three.js

[@askKlaus](https://x.com/askKlaus/status/2126181134178349400) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2126181134178349400/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2126181134178349400?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
GPT-6.2 Astra vs Gemini Neon

I gave them both the exact same prompt 

“Build a single-file HTML page using Three.js: a helicopter flying through a storm at night over the ocean. Rain, lightning, rough waves, searchlight, and a slowly orbiting camera. No external assets, everything in code.”

GPT-6.2 Astra (max): 42m 9s
Gemini Neon (xhigh): 11m 58s

Astra is still the best model I’ve seen for 3D modeling, and I don’t see anything coming close.

But Neon nailed the atmosphere.

Dark skies, heavy rain, rough waters. It genuinely looks like a helicopter flying through an actual night storm.

Neon got the closest to what was asked.
```

### Rome's Trevi Fountain built in Three.js

[@happycapyai](https://x.com/happycapyai/status/2126264722492428688) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2126264722492428688/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2126264722492428688?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
Rome’s Trevi Fountain, a few minutes after sunset.

Two models used the same reference photo to build a Three.js scene you can explore on foot. Watch how the view changes as the cameras move along the basin.

Claude Fable 5.2: ~1 hr · $78.26
GPT-6.2 Astra: ~2.5 hrs · $35.12

Can you tell one cost a few dozen bucks more than the other? Prompt in the comments 👇
```

### Camera glide through a basalt sea cave

[@notlikeryo_](https://x.com/notlikeryo_/status/2126294991999848631) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2126294991999848631/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2126294991999848631?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
someone just ran the same three.js prompt through gpt-6.2 astra and gemini 4 neon: a 20 second camera glide through a basalt sea cave toward a sunset arch

> astra: $9.86, 1h 11 min
> neon: $12.90, 1h 35 min
> in the clip, astra's waves break over the rocks while neon's water stays mostly flat and glassy

test by @teddyaisi

astra came in better, cheaper and faster on this one
```

### Two models building a DeLorean in Blender

[@noclipepe](https://x.com/noclipepe/status/2126381294569292123) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2126381294569292123/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2126381294569292123?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
Opus 5.6 vs GPT-6.2 Astra built a DeLorean in Blender

No 3D assets. Nobody touched Blender. Just Python

Opus 5.6: 21 min, routing
GPT-6.2 Astra: 11 min, $1.08

How it works:
· the model writes a Python script, Blender runs it in the background
· after every stage it renders a snapshot, checks it and fixes what's off
· the right side of the video is exactly those snapshots

Free template + prompt in the reply
```

### Comparison of models visualizing how a turbocharger works

[@HavisT83099](https://x.com/HavisT83099/status/2126657735810838549) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2126657735810838549/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2126657735810838549?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
GPT-6 Astra built a turbo that looks like it already blew up 💀

One prompt: show how a turbocharger actually works.

🥇 Claude Fable 5.2: $10.09 · 16 min
🥈 Claude Opus 5.5: $7.82 · 18 min
🥉 GPT-6.2 Astra: $2.17 · 3 min
💀 GPT-6 Astra: $4.77 · 11 min

Fable sliced it clean down the middle. Red-hot turbine on one side, blue air getting packed into the compressor on the other, and the boost needle climbs as it spins up.

Opus went realistic, with glowing iron and sparks spitting out of the turbine.

GPT-6.2 Astra finished in under 3 minutes and made it look like a textbook page.

GPT-6 Astra left every part floating a few inches from the next one 😭
```

### Simulations of a shifting manual gearbox

[@HavisT83099](https://x.com/HavisT83099/status/2126811305507958882) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2126811305507958882/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2126811305507958882?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
GPT-6 Astra's gear stick is just floating above the gearbox 💀

One prompt: show how a manual gearbox shifts.

🥇 Claude Fable 5.2: $6.27 · 19 min
🥈 Claude Opus 5.5: $4.11 · 22 min
🥉 GPT-6.2 Astra: $2.19 · 5 min
💀 GPT-6 Astra: $1.51 · 8 min

Fable got it. The stick walks the H pattern 1 through 5, every gear it locks lights up orange, and the speedo climbs with each shift.

Opus built the most real looking box, flywheel and all, and it even slips through neutral between shifts like a real one.

GPT-6.2 Astra made it look like a page from a car manual. Clean, but 5th gear only gets you to 72 km/h.

GPT-6 Astra made the whole thing see-through and parked the shifter a few inches above it 😭
```

### Four AI models building mechanical engines compared

[@kinderlayer](https://x.com/kinderlayer/status/2126996434817781889) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2126996434817781889/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2126996434817781889?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
this is f*cking mental - four AIs, two words (build an engine), four completely different machines.

Claude Fable 5.2 · GPT-6.2 Astra · Gemini 4 Neon · Grok 4.7

radial, inline, a tight V... and whatever Grok cooked up in the corner. same prompt, zero edits.

one of these costs way more to run than the rest, and it's not the one you'd guess.

which engine would you actually put in a car?
```

### Samurai drawing katana on a sakura bridge

[@HavisT83099](https://x.com/HavisT83099/status/2127032777296040337) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2127032777296040337/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2127032777296040337?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
Blind test. One of these is Claude Opus 5.5, the other is GPT-6.2 Astra.

Same prompt: a samurai on a sakura bridge draws his katana, wind tears the petals off the trees.

Left: 6 min, $5.62
Right: 28 min, $9.91

No assets, no reference photo, one shot each.

Which one is Opus? Answer drops in the replies in 2 hours 👀
```

### Red dragon attacking a cliffside castle comparison

[@HavisT83099](https://x.com/HavisT83099/status/2127168684149878935) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2127168684149878935/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2127168684149878935?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
Blind test, round 2. I gave Claude Opus 5.5 and GPT-6.2 Astra the exact same prompt and hid the names.

The prompt: a red dragon swoops over a castle on a sea cliff at sunset and sets the walls on fire.

/ Left: 27 min, $9.00
/ Right: 4 min, $7.98

One try each, I didn't touch the code.

Which one is Opus? Answer goes in the replies in 2 hours 👀
```

### Walking AT-AT built in Three.js versus Blender

[@EvaahereAi](https://x.com/EvaahereAi/status/2127261627351511096) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2127261627351511096/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2127261627351511096?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
Why is everyone still using Blender for AI-generated 3D when Three.js exists?

I gave GPT-6.2 Astra the same task twice on XHigh: build a walking AT-AT

Three.js - 48 minutes and $14.86
Blender - 2 hours 15 minutes and $22.65

Watch both walkers in motion. Which one wins? 👀
```

### Alhambra Court of the Myrtles at Dusk

[@happycapyai](https://x.com/happycapyai/status/2127711674199371939) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2127711674199371939/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2127711674199371939?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
The Alhambra’s Court of the Myrtles at dusk. Two models used the same prompt to recreate it in Three.js. Watch the tower’s reflection as you walk along the pool.

Fable 5.2: $34.35
GPT-6.2 Astra: $16.06

Which courtyard would you rather explore? Full prompt in the replies 👇
```

### Fushimi Inari torii tunnel rendered in Blender

[@mizugame_22](https://x.com/mizugame_22/status/2127742008999485656) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2127742008999485656/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2127742008999485656?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
Claude Fable 5.2 / GPT-6.2 Astra / Gemini 4 Neon に、同じ1行で「晴れた昼の伏見稲荷」を Blender で作らせました。

頼んだ1行はこれです。
「木漏れ日の差す晴れた昼の、伏見稲荷大社の千本鳥居を、写真と見まがうほど写実的に。」

上から Fable 5.2、Astra、Neon。どれも自分で Blender を動かして、描いては見て直すのをくり返しています（37回・24回・18回）。
Fable は木漏れ日の縞が落ちるトンネルの中から、Astra は石灯籠と森の入口から、Neon は石段を上るトンネルを。同じ1行でも、入り方がまるで違いました。

どれがいちばん好きですか。

Same one-line prompt, three AIs: Claude Fable 5.2 (top), GPT-6.2 Astra, Gemini 4 Neon. Fushimi Inari's torii tunnel at sunny noon, built and rendered in Blender.

外から取った素材は CC0（Poly Haven）だけ。曲は合成です。
全部 Blender（@Blender）。Claude Fable 5.2・GPT-6.2 Astra・Gemini 4 Neon で作りました。
```

### Kitten on pancakes Three.js comparison

[@kaji0x](https://x.com/kaji0x/status/2127904528976482466) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2127904528976482466/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2127904528976482466?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
I gave GPT-6.2 Astra and Claude Opus 5.5 the same Three.js prompt: a kitten jumps onto a stack of pancakes, and a pat of butter has to flip and land between its ears. 

(Yes, I was trying to come up with the cutest thing possible😃)

Astra understood the assignment much better. Opus, as always, did its own thing, but with much better quality.

Full prompt👇
```

### Sagrada Família walkable Three.js scene comparison

[@happycapyai](https://x.com/happycapyai/status/2128092619805012285) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2128092619805012285/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2128092619805012285?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
Barcelona’s Sagrada Família in the afternoon light.

Two models used the same prompt to build a walkable Three.js scene.

GPT-6.2 Astra: $17.49
Fable 5.2: $26.58dwds

Which version gives you a better sense of the nave’s height? Prompt in the replies 👇
```

### Highway racing game comparison between two AI models

[@krypxbt](https://x.com/krypxbt/status/2128259137066659939) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2128259137066659939/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2128259137066659939?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
gave gpt-6.2 astra and fable 5.2 the same prompt

"build a highway racing game"

same prompt. both from scratch

astra: 34 min, $6.71
fable 5.2: 47 min, $12.40

astra built a sunny coastal highway
palm trees, wet asphalt, locked at ~160

fable built a whole city at sunset
skyscrapers, trucks, a x10 combo, 190+ on the speedo
and a tunnel nobody asked for

score went 10k → 69k in 18 seconds

astra was faster and cheaper
fable built a world

raw split in the video

is a tunnel worth $5.69?
```

### Rainy night in Dotonbori rendered in Blender

[@mizugame_22](https://x.com/mizugame_22/status/2128466784365735960) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2128466784365735960/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2128466784365735960?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
Claude Fable 5.2 / GPT-6.2 Astra / Gemini 4 Neon に、同じ1行で「雨の夜の道頓堀」を Blender で作らせました。

頼んだ1行はこれです。
「雨の夜、ネオンが川面に映る大阪・道頓堀を、写真と見まがうほど写実的に。」

上から Fable 5.2、Astra、Neon。どれも自分で Blender を動かして、描いては見て直すのをくり返しています（20回・30回・18回）。
Fable は雨にかすむ看板の谷を川の真ん中から、Astra は鯛の立体看板の並ぶ岸を手すり越しに、Neon は提灯と縦看板の川筋を橋の手前から。同じ1行でも、見せ方がそれぞれ違いました。

どれがいちばん好きですか。

Same one-line prompt, three AIs: Claude Fable 5.2 (top), GPT-6.2 Astra, Gemini 4 Neon. Osaka's Dotonbori on a rainy night, built and rendered in Blender.

外から取った素材は CC0（Poly Haven）だけ。曲は合成です。
全部 Blender（@Blender）。Claude Fable 5.2・GPT-6.2 Astra・Gemini 4 Neon で作りました。
```

### A snowcat in a blizzard at night

[@0xLupenn](https://x.com/0xLupenn/status/2128492068553019447) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2128492068553019447/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2128492068553019447?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
Caterpillar charges $800,000 for one real snowcat. A 19-year-old freelancer on Fiverr just built two for a client using nothing but AI - and the whole job cost him $0.83 in API calls

Claude Opus 5.6 vs GPT-6.2 Astra. One prompt - snowcat in a blizzard at night. Astra came back in 20 minutes with a red PistenBully and a front plow cutting through snow. Opus took 37 and built a yellow industrial groomer with exhaust smoke and snow flying off the blade in real time

Particle physics on every snowflake, volumetric lighting through the storm, drone camera orbiting the scene. No 3D artist, no render farm, no $10,000 Blender license. Two prompts and a lunch break

A VFX studio would quote you $15,000 and three weeks for one of these. This kid sold both before dinner
```

### Knight and giant wolf on a frozen lake

[@Lummox_eth](https://x.com/Lummox_eth/status/2128510534701998093) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2128510534701998093/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2128510534701998093?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
I asked 4 AI models to build the same fantasy game scene:

One knight. One giant wolf. A frozen lake. 🐺⚔️

🥇 Fable 5.2 — 28 min · $18
🥈 GPT-6.2 Astra — 36 min · $24
🥉 Kimi — 49 min · $32
💀 Opus 5.5 — 63 min · $41

The cheapest looks like a game I’d actually play.

Which one are you booting up? 👀
```

### Browser GTA-Style Game Comparison

[@Solenxp](https://x.com/Solenxp/status/2129300289140220121) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2129300289140220121/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2129300289140220121?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
chatgpt vs a chinese model most people haven't heard of. same task: a gta-style game in a browser tab. gpt-6.2 astra on top, step 5 on the bottom

or make your own tonight. the claude code prompt is in the reply

two different devs, two different prompts, same job. here's what each model shipped:

> astra: a rainy harbor city at dusk, written in code. every car built procedurally down to the lights and the interior. wet roads, a cockpit view, dispatcher messages on the hud. the characters are the one part it didn't write: an image model drew them, tripo turned them into 3d, then astra rigged them
> step 5, running inside claude code: a 1986 beach strip in the vice city style. drivable cars, people on the sidewalks, a minimap, palm shadows across the road, e to take a car, c for a drone view. the dev's own verdict: not perfect, but playable

astra's city looks like a rainy console game and step 5's looks like a postcard from 1986. which one are you playing first?
```

### Comparison of a Three.js travertine bathtub scene

[@likka_ailive](https://x.com/likka_ailive/status/2129787970765128118) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2129787970765128118/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2129787970765128118?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
今天换个风格，用暖奶白棚配色，用同一段纯代码 Three.js 提示词考了三家：酒店下沉洞石浴池 + 滴水涟漪 + 奶冻小黄鸭 🛁🐥

先放主力对决（全是单文件离线直出，零外部模型和贴图）：
▲ 上屏 GPT-6.2-Astra (xhigh)：23m 53s · 43 KB（Codex 订阅）
▼ 下屏 Gemini 4 Neon (High)：10m 29s · 67 KB（agy Pro 订阅）

一边精工雕细节，一边速度直接砍半。不剧透，单看观感和水波质感你投上面还是下面？👇

（还顺手跑了 GPT-6.2-Sol xhigh，和完整提示词一起放评论区）
```

### Browser battle royale game comparison

[@nataliexbz](https://x.com/nataliexbz/status/2129963439384662375) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2129963439384662375/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2129963439384662375?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
gpt-6.2 astra built f**king fortnite in a browser tab. in 24 minutes.

claude fable 5.2 built one too. it took 164.

and it's literally fortnite: you harvest wood, stone and metal with a pickaxe, throw up walls, floors and ramps, glide in from the sky, loot rare guns, and a storm squeezes 24 players into a shrinking circle until one is left

the prompt: "a hyper-realistic, cinematic 3d third-person battle royale shooter that looks like a current big-budget console game running in the browser". one shot, no follow-ups

fable: 1,022 lines, 2 files
astra: 1,091 lines, 6 files

nobody touches the controls. both games play themselves with bots

fable's island is sunny: a pickaxe swinging at a tree, a rocket launcher, a wooden wall thrown up mid-fight, VICTORY on a snowy peak

astra went dark: rain on a car with its headlights on, and a giant wall of blue lightning with a hero hanging on a cable beside it

the scorecard: fable 33, astra 29. it works 8 vs 6, follows prompt 7 vs 6, looks 6 vs 5. astra only took extras, 7 vs 6

so almost 7x the time bought fable 4 points. and on the channel's season table astra still leads, 5 wins to fable's 3

play both:

01 / fable's fortnite → opens in your browser, wasd + mouse: https://stobro.github.io/promptbattles-arena/2026-12-06-stormline/a.html

02 / astra's fortnite → same controls, q to build, e to harvest: https://stobro.github.io/promptbattles-arena/2026-12-06-stormline/b.html

03 / source code → every line each model wrote: https://github.com/stobro/promptbattles-arena/tree/main/2026-12-06-stormline

04 / three.js → the free 3d engine both games run on: https://threejs.org

which one would you drop into?
```

### Eiffel Tower Construction in Blender Model Comparison

[@0xileri](https://x.com/0xileri/status/2130317460196725153) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2130317460196725153/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2130317460196725153?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
I gave GPT-6.2 Astra and Claude Opus 5.5 the exact same prompt: build the Eiffel Tower's construction from 1887 to 1889 in Blender. With no reference image.

- GPT-6.2 Astra: Took 1:51 Minutes and $0.23.
- Claude Opus 5.5: Took 10:21 Minutes and $1.31.

Astra was 5.6× faster and 5.6× cheaper. Opus wrote nearly 3× the code and put more detail into the tower.

Which tower is better? 👇
```

### Snow globe generation comparison between Astra and Opus

[@low_perplexity](https://x.com/low_perplexity/status/2130320366807531602) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2130320366807531602/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2130320366807531602?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
astra 6.2 cooked opus 5.6 💀

prompt just two words: snow globe

gpt-6.2 astra: 6 min. chimney smoke, fairy lights, gifts under the tree, a sled
opus 5.6: 34 min. real glass and a church, but grey trees and a shake you barely see

the hyped one took 5x longer and lost

let it snow or let it go?
```

### Santa flying over New York at night comparison

[@lateascent](https://x.com/lateascent/status/2130321639518716189) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2130321639518716189/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2130321639518716189?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
f*ck, chatgpt flew santa over new york in 11 minutes. claude needed 26.

same prompt, 2 fresh threads in t3 code: santa's sleigh over new york at night, 9 reindeer, a glowing red nose, a 15 second loop.

claude opus 5.5, 26 min: the better city. the empire state against the moon, a gold sparkle trail, a dive down the avenue. but santa stays tiny in most shots.

gpt-6.2-astra, 11 min: a big santa you can actually see, all 9 reindeer galloping, and the camera swings around to the front of the team.

top or bottom?
```

### Building demolition simulation across four AI models

[@0xSatoshiv](https://x.com/0xSatoshiv/status/2130368623805931890) · [Watch](https://www.sandbase.ai/lab/media/x/gpt-6-2-astra/2130368623805931890/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gpt-6-2-astra/2130368623805931890?utm_source=github&utm_medium=docs&utm_campaign=awesome-gpt-6-2-astra&utm_content=prompt-index)

```text
The $25 demolition looks like a movie. The $114 one looks like a LEGO set in a dust storm 😭

Same prompt for all four: demolish a building with an excavator.

GPT-6.2 Astra → $25 / 27 min
GPT-6 Astra → $9 / 34 min
Fable 5.2 → $87 / 77 min
Opus 5.5 → $114 / 121 min

GPT-6 Astra was the cheapest. I’d pay the extra $16 for 6.2, though. The chipped paint and battered bucket make it look like that excavator has actually seen a job site.

Opus took two hours and still looks like it came out of a toy box 💀

Which one are you hiring? 👀

Chek Claude Motion Design Guide bellow ↓
```
