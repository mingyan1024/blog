+++
date = '2026-11-20T17:43:50+08:00'
draft = false
title = 'Kaggle 免费双显卡教程：零成本跑开源大模型（Qwen3 + Stable Diffusion XL 实战）'
tags = ['Kaggle', '免费GPU', '免费显卡', 'Kaggle教程', '开源大模型', 'Qwen3', 'Stable Diffusion XL', '文生图', 'AI绘画', '云服务器', 'Free GPU', 'Notebook']
description = '相关指令请参考下面内容'
categories = ['ai相关']
+++

# Kaggle 视频代码汇总
 
## 一、基础操作
 
### 1. Markdown 单元格备注
```
hello 这里是 kaggle 平台。
```
 
### 2. 查看显卡信息
```
!nvidia-smi
```
 
### 3. 检测 PyTorch 和 GPU
```python
import torch
 
print("PyTorch版本：", torch.__version__)
print("CUDA是否可用：", torch.cuda.is_available())
print("GPU数量：", torch.cuda.device_count())
 
for i in range(torch.cuda.device_count()):
    print(f"GPU {i}：", torch.cuda.get_device_name(i))
```
 
### 4. 保存版本时的备注
```
save my code
```
 
---
 
## 二、案例一：文生图（单卡）
 
> 先开启右侧 Internet 开关
 
### 5. 安装依赖
```
!pip install -q compel
```
 
### 6. 加载文生图模型
```python
import torch, time
from diffusers import StableDiffusionXLPipeline, EulerAncestralDiscreteScheduler
from compel import Compel, ReturnedEmbeddingsType
 
pipe = StableDiffusionXLPipeline.from_pretrained(
    "cagliostrolab/animagine-xl-3.1",
    torch_dtype=torch.float16,
    use_safetensors=True,
).to("cuda")
 
pipe.scheduler = EulerAncestralDiscreteScheduler.from_config(pipe.scheduler.config)
pipe.vae.enable_tiling()
pipe.vae.enable_slicing()
 
compel = Compel(
    tokenizer=[pipe.tokenizer, pipe.tokenizer_2],
    text_encoder=[pipe.text_encoder, pipe.text_encoder_2],
    returned_embeddings_type=ReturnedEmbeddingsType.PENULTIMATE_HIDDEN_STATES_NON_NORMALIZED,
    requires_pooled=[False, True],
    truncate_long_prompts=False,
)
```
 
### 7. 生成图片
```python
prompt = ("masterpiece, best quality, 1girl, solo, long silver hair, wavy hair, "
          "heterochromia, blue and gold eyes, sharp eyes, gentle smile, looking at viewer, "
          "white and blue dress, high neckline, collared dress, ribbon, "
          "upper body, flower field, cherry blossom petals, sunset, rim light, "
          "wholesome, anime style")
 
negative = ("lowres, worst quality, bad anatomy, bad hands, extra fingers, deformed, blurry, "
            "jpeg artifacts, text, watermark, 3d, realistic, monochrome, nsfw, child, loli, "
            "chibi, cleavage, navel, bare shoulders, revealing clothes, large breasts, "
            "sexually suggestive, underwear, swimsuit, see-through")
 
cond, pooled = compel(prompt)
neg_cond, neg_pooled = compel(negative)
cond, neg_cond = compel.pad_conditioning_tensors_to_same_length([cond, neg_cond])
 
start = time.time()
result = pipe(
    prompt_embeds=cond,
    pooled_prompt_embeds=pooled,
    negative_prompt_embeds=neg_cond,
    negative_pooled_prompt_embeds=neg_pooled,
    width=832,
    height=1216,
    num_inference_steps=28,
    guidance_scale=6.5,
    generator=torch.Generator("cuda").manual_seed(40),
)
 
image = result.images[0]
image.save("/kaggle/working/animagine_test.png")
print("耗时:", round(time.time() - start, 2), "秒")
display(image)
```
 
### 8. 让 AI 写代码的提问
```
请帮我生成代码，我希望在kaggle平台，跑文生图模型。
```
 
---
 
## 三、案例二：双卡联动（Qwen 写提示词 + SDXL 画图）
 
> 先在右侧 Input 里添加 Qwen3 1.7B (transformers) 模型
 
### 9. 安装依赖
```
!pip install -q compel
```
 
### 10. 查找 Qwen 模型路径
```python
import os
for d, _, fs in os.walk("/kaggle/input"):
    if "config.json" in fs:
        print(d)
```
 
### 11. 加载 Qwen3 到第二块卡（cuda:1）
```python
import torch, re
from transformers import AutoModelForCausalLM, AutoTokenizer
 
llm_path = "/kaggle/input/models/qwen-lm/qwen-3/transformers/1.7b/1"
 
print("⏳ 正在加载 Qwen3...")
llm_tokenizer = AutoTokenizer.from_pretrained(llm_path)
llm = AutoModelForCausalLM.from_pretrained(
    llm_path, torch_dtype=torch.float16
).to("cuda:1")   # 只有一张卡就改成 "cuda"
 
SYSTEM_PROMPT = """You are a Stable Diffusion XL anime prompt expert.
Convert the user's Chinese idea into English Danbooru-style tags.
Rules:
1. Output ONLY comma-separated English tags. No explanation, no Chinese, no newline.
2. Use 20-25 tags. Never repeat a tag.
3. Be specific: subject, appearance, outfit or equipment, pose, scene, lighting, colors.
4. Avoid vague filler words like intense, dynamic, vivid.
Example:
User: 绘制一个机甲战斗的图像
Output: masterpiece, best quality, mecha, no humans, giant robot, silver armor, glowing blue eyes, mechanical joints, shoulder cannons, energy sword, dynamic pose, battle, explosion, ruined city, smoke, dramatic lighting, from below, cinematic composition, anime style
Example:
User: 穿红色和服的黑发少女,雪夜神社
Output: masterpiece, best quality, 1girl, solo, long black hair, red kimono, obi, calm expression, looking at viewer, shrine, snow, night, lantern, cowboy shot, rim light, anime style"""
 
PREFIX = "masterpiece, best quality,"
 
 
def expand_prompt(user_text, max_new_tokens=120):
    messages = [
        {"role": "system", "content": SYSTEM_PROMPT},
        {"role": "user", "content": user_text},
    ]
    text = llm_tokenizer.apply_chat_template(
        messages, tokenize=False, add_generation_prompt=True,
        enable_thinking=False,
    )
    text += PREFIX
    inputs = llm_tokenizer([text], return_tensors="pt").to(llm.device)
    with torch.no_grad():
        out = llm.generate(
            **inputs,
            max_new_tokens=max_new_tokens,
            temperature=0.7, top_p=0.8, top_k=20, do_sample=True,
            repetition_penalty=1.15,
            no_repeat_ngram_size=3,
        )
    reply = llm_tokenizer.decode(
        out[0][inputs.input_ids.shape[1]:], skip_special_tokens=True
    )
    reply = PREFIX + reply
    reply = re.sub(r"<think>.*?</think>", "", reply, flags=re.DOTALL)
    reply = re.sub(r"[\u4e00-\u9fff]+", "", reply)
    reply = reply.split("\n")[0]
    return reply.strip(" ,")
 
 
def dedupe_and_fit(prompt, tokenizer, max_tokens=75):
    """只做两件事:去重复标签;超过 CLIP token 上限就从尾部裁掉"""
    seen, tags = set(), []
    for t in prompt.split(","):
        t = re.sub(r"\s+", " ", t).strip()
        k = t.lower()
        if len(k) < 2 or k in seen:
            continue
        seen.add(k)
        tags.append(t)
    while len(tags) > 1:
        n = len(tokenizer(", ".join(tags), add_special_tokens=False).input_ids)
        if n <= max_tokens:
            break
        tags.pop()          # 从尾部裁剪
    return ", ".join(tags)
 
 
print("✅ Qwen3 加载完成")
print("所在设备:", llm.device)
print("参数量: %.2fB" % (sum(p.numel() for p in llm.parameters()) / 1e9))
```
 
### 12. 加载文生图模型到第一块卡（cuda:0）
```python
from diffusers import StableDiffusionXLPipeline, EulerAncestralDiscreteScheduler
from compel import Compel, ReturnedEmbeddingsType
 
pipe = StableDiffusionXLPipeline.from_pretrained(
    "cagliostrolab/animagine-xl-3.1",
    torch_dtype=torch.float16,
    use_safetensors=True,
).to("cuda:0")
 
pipe.scheduler = EulerAncestralDiscreteScheduler.from_config(pipe.scheduler.config)
pipe.vae.enable_tiling()
pipe.vae.enable_slicing()
 
compel = Compel(
    tokenizer=[pipe.tokenizer, pipe.tokenizer_2],
    text_encoder=[pipe.text_encoder, pipe.text_encoder_2],
    returned_embeddings_type=ReturnedEmbeddingsType.PENULTIMATE_HIDDEN_STATES_NON_NORMALIZED,
    requires_pooled=[False, True],
    truncate_long_prompts=False,
)
print("模型加载完成")
```
 
### 13. 一句话想法 → 提示词 → 出图
```python
import time
 
NEGATIVE = ("lowres, worst quality, bad anatomy, bad hands, extra fingers, deformed, blurry, "
            "jpeg artifacts, text, watermark, 3d, realistic, monochrome, nsfw, child, loli, "
            "chibi, cleavage, navel")
 
 
def draw(idea, seed=42, width=832, height=1216):
    raw = expand_prompt(idea)
    print("Qwen 原始输出:\n", raw, "\n")
 
    prompt = dedupe_and_fit(raw, pipe.tokenizer)
    print("最终提示词:\n", prompt, "\n")
 
    start = time.time()
    img = pipe(
        prompt=prompt,
        negative_prompt=NEGATIVE,
        width=width, height=height,
        num_inference_steps=28, guidance_scale=6.5,
        generator=torch.Generator("cuda:0").manual_seed(seed),
    ).images[0]
    print("耗时:", round(time.time() - start, 1), "秒")
    img.save(f"/kaggle/working/draw_{seed}.png")
    return img
 
 
# 在这里输入你的想法
idea = "一个穿红色和服的黑发少女,盘发,发簪,手里提着灯笼,雪夜的神社,温暖的灯光"
# idea = "一个穿银白色机甲,背后有蓝色能量翼,手持光束步枪,站在废墟城市上空,夕阳,科幻感"
 
display(draw(idea))
```
 

---

付费咨询，远程一对一指导，请联系：gao_mygoh 。