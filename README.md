# 老牧师口音GPT-SoVITS生成器

macOS 版（在 Apple Silicon 上测试通过）

- 前往[Releases](https://github.com/cubk1/laomushi-tts/releases)下载两个文件
    * `laomushi-e20.ckpt`
    * `laomushi_v2_e16.pth`
- 放置这两个文件到`weights`文件夹
- 安装[GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS)（见下文）
- 设置环境变量：`export GSV_HOME=GPT-SoVITS路径`
- 使用GPT-SoVITS中的venv运行main.py

## 安装 GPT-SoVITS

需要 [Homebrew](https://brew.sh) 和 Xcode 命令行工具（`xcode-select --install`）。

```bash
brew install uv ffmpeg

git clone https://github.com/RVC-Boss/GPT-SoVITS.git ~/GPT-SoVITS
cd ~/GPT-SoVITS
uv venv venv --python 3.11 --seed
source venv/bin/activate
uv pip install cmake wheel 'setuptools<81' torch==2.7.0 torchaudio==2.7.0
uv pip install -r extra-req.txt --no-deps
uv pip install -r requirements.txt torch==2.7.0 torchaudio==2.7.0 resampy

# 下载预训练模型
hf download lj1995/GPT-SoVITS --include "chinese-hubert-base/*" "chinese-roberta-wwm-ext-large/*" "sv/*" --local-dir GPT_SoVITS/pretrained_models
mkdir -p GPT_SoVITS/pretrained_models/fast_langdetect
curl -LO https://huggingface.co/XXXXRT/GPT-SoVITS-Pretrained/resolve/main/G2PWModel.zip
curl -LO https://huggingface.co/XXXXRT/GPT-SoVITS-Pretrained/resolve/main/nltk_data.zip
unzip G2PWModel.zip -d GPT_SoVITS/text
unzip nltk_data.zip -d venv
rm G2PWModel.zip nltk_data.zip
```

## 运行

在本项目目录下执行：

```bash
export GSV_HOME="$HOME/GPT-SoVITS"

# 交互模式，输入文字后回车即可合成并播放
$GSV_HOME/venv/bin/python main.py

# 合成一句话，可指定输出文件
$GSV_HOME/venv/bin/python main.py "今天天气不错" out.wav
```

首次运行会自动下载语言检测模型。默认使用 CPU 推理（Apple Silicon 上比 MPS 快），可用环境变量 `TTS_DEVICE` 修改。

输出音频保存在本目录 `tts_out/` 下。
