# Soup · CapyRiver

[English](#en) · [简体中文](#zh) · [Русский](#ru) · [Қазақша](#kk)

<a id="en"></a>

## English: first fine-tune

**What it does:** This is CapyRiver’s fork of [Soup upstream](https://github.com/MakazhanAlpamys/Soup). Soup is a CLI for configuring, training, testing and exporting models. The commands below install the upstream package, not the fork.

**Quick start:** Use Python 3.11–3.13 in a fresh virtual environment. Generate `soup.yaml`, choose an accessible base model, set `data.train` to your own JSONL and set `output: ./output`. Start small, run `soup doctor` and test a prompt that wasn’t in training.

**Try it:** If training dependencies are missing, install the `[train]` extra. If memory is tight, try a smaller model or reduce sequence length or batch size. `stream_layers: true` is optional and still beta; hardware needs depend on the exact run.

```bash
pip install "soup-cli[train]"
soup init --template chat
# Edit soup.yaml before proceeding.
soup doctor --config soup.yaml
soup train --config soup.yaml
soup chat --model ./output
```

**Example JSONL row (one row is not a training set):**

```jsonl
{"instruction":"Explain what a checksum is in one sentence.","input":"","output":"A checksum is a short value computed from data to detect accidental changes."}
```

---

<a id="zh"></a>

## 简体中文：第一次微调

**用途:** 这是 [Soup 上游项目](https://github.com/MakazhanAlpamys/Soup) 的 CapyRiver 派生仓库。Soup 是用于配置、训练、测试和导出模型的命令行工具。下面安装的是上游发布包，不是这个派生仓库。

**快速开始:** 使用 Python 3.11–3.13 和独立虚拟环境。生成 `soup.yaml`，选一个可以访问的基础模型，让 `data.train` 指向自己的 JSONL，并设置 `output: ./output`。先用小规模数据运行 `soup doctor`，训练后用训练集之外的提示测试。

**试试看:** 缺少训练依赖时，安装 `[train]` 可选依赖组。显存不足时，可以先换小模型或缩短序列、减小批大小。`stream_layers: true` 仍是可选的测试功能，硬件要求取决于实际配置。

```bash
pip install "soup-cli[train]"
soup init --template chat
# Edit soup.yaml before proceeding.
soup doctor --config soup.yaml
soup train --config soup.yaml
soup chat --model ./output
```

**JSONL 示例（单条记录不构成训练集）:**

```jsonl
{"instruction":"Explain what a checksum is in one sentence.","input":"","output":"A checksum is a short value computed from data to detect accidental changes."}
```

---

<a id="ru"></a>

## Русский: первое дообучение

**Что это:** Это форк CapyRiver от [основного репозитория Soup](https://github.com/MakazhanAlpamys/Soup). Soup настраивает, обучает, проверяет и экспортирует модели через командную строку. Команды ниже ставят официальный пакет, а не форк.

**Быстрый старт:** Возьми Python 3.11–3.13 и отдельное виртуальное окружение. Создай `soup.yaml`, выбери доступную базовую модель, укажи свой JSONL в `data.train` и поставь `output: ./output`. Начни с маленькой выборки, запусти `soup doctor`, а после обучения проверь запрос, которого в этой выборке не было.

**На практике:** Если не хватает зависимостей, установи пакет с `[train]`. При нехватке видеопамяти начни с модели поменьше, меньшей длины или батча. Потоковая загрузка `stream_layers: true` опциональна и пока в бете; требования зависят от запуска.

```bash
pip install "soup-cli[train]"
soup init --template chat
# Edit soup.yaml before proceeding.
soup doctor --config soup.yaml
soup train --config soup.yaml
soup chat --model ./output
```

**Пример строки JSONL (одной строки недостаточно для обучения):**

```jsonl
{"instruction":"Explain what a checksum is in one sentence.","input":"","output":"A checksum is a short value computed from data to detect accidental changes."}
```

---

<a id="kk"></a>

## Қазақша: алғашқы қосымша үйрету

**Не істейді:** Бұл [негізгі Soup жобасының](https://github.com/MakazhanAlpamys/Soup) CapyRiver форкі. Soup модельді баптауға, үйретуге, тексеруге және экспорттауға арналған пәрмен жолы құралы. Төмендегі пәрмендер форкті емес, ресми пакетті орнатады.

**Жылдам бастау:** Python 3.11–3.13 нұсқасын және жаңа виртуалды ортаны пайдаланыңыз. `soup.yaml` жасап, қолжетімді негізгі модельді таңдаңыз, `data.train` өрісіне өз JSONL файлыңызды енгізіңіз және `output: ./output` мәнін қойыңыз. Шағын деректерден бастаңыз, `soup doctor` іске қосыңыз және кейін үйрету жиынына кірмеген сұрауды тексеріңіз.

**Мысал:** Тәуелділіктер жетпесе, пакетті `[train]` қосымшасымен орнатыңыз. Бейнежады жетпесе, кішірек модель қолданыңыз немесе тізбек ұзындығы мен пакет көлемін азайтыңыз. `stream_layers: true` міндетті емес бета мүмкіндік; жабдық талабы баптауларға байланысты.

```bash
pip install "soup-cli[train]"
soup init --template chat
# Edit soup.yaml before proceeding.
soup doctor --config soup.yaml
soup train --config soup.yaml
soup chat --model ./output
```

**JSONL жолының мысалы (бір жол үйрету жиыны бола алмайды):**

```jsonl
{"instruction":"Explain what a checksum is in one sentence.","input":"","output":"A checksum is a short value computed from data to detect accidental changes."}
```

[Data formats](data.md) · [Models](models.md) · [Training](training.md) · [Performance](performance-and-quantization.md) · [Export](serving-and-export.md) · [Full README](../README.md)
