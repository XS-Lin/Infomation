# ローカル試験環境 #

## Main ##

### 参考資料 ###

[powershell about_Operators](https://learn.microsoft.com/ja-jp/powershell/module/microsoft.powershell.core/about/about_operators?view=powershell-7.3)

### 開発環境 ###

#### 環境変数 ####

* PATHに以下を追加

~~~powershell
%CUDA_PATH%
%JAVA_HOME%\bin
%GRADLE_HOME%\bin
%GRAPHVIZ_HOME%\bin
%USERPROFILE%\go\bin
~~~

#### JAVA ####

~~~powershell
# バージョン確認
java --version

# 環境変数確認
$Env:JAVA_HOME
$Env:GRADLE_HOME
$Env:GRAPHVIZ_HOME
# PATHに追加 %JAVA_HOME%\bin;%GRADLE_HOME%\bin;%GRAPHVIZ_HOME%\bin;
#[Environment]::SetEnvironmentVariable('JAVA_HOME', 'C:\tools\jdk\corretto_aws\jdk17.0.8_8', 'User')
[Environment]::SetEnvironmentVariable('GRADLE_HOME', 'C:\tools\gradle\gradle-9.9.3', 'User')
[Environment]::SetEnvironmentVariable('JAVA_HOME', 'C:\tools\jdk\oracle\jdk-27.0.1.1', 'User')
[Environment]::SetEnvironmentVariable('GRAPHVIZ_HOME', 'C:\tools\graphviz\Graphviz-16.1.2-win64', 'User')
~~~

* [VisualVM](https://visualvm.github.io/download.html)
  * [getting start](https://visualvm.github.io/gettingstarted.html)

~~~powershell
C:\tools\visualvm\visualvm_222\bin\visualvm.exe --jdkhome "$Env:JAVA_HOME" --userdir "C:\Temp\visualvm_userdir"
~~~

#### Go lang ####

~~~powershell
# 環境変数確認
go env

# ----- 2026/10/17 ----------------
# バージョン確認
go version # go version go1.27.2 windows/amd64
~~~

#### Python ####

* Python 3.12
  * `%USERPROFILE%\AppData\Local\Programs\Python\Python312`
* Python 3.13
  * `%USERPROFILE%\AppData\Local\Programs\Python\Python313`
* Python 3.14
  * `%USERPROFILE%\AppData\Local\Programs\Python\Python314`

~~~powershell
# pipサンプル
pip --python=<env> install <package>
pip config set global.require-virtualenv true

# ----- 2026/10/17 ----------------
py --list # 3.12 ~ 3.15
py -V # Python 3.15.0
py -3.14 -V # Python 3.14.8
py -3.13 -V # Python 3.13.16
py -3.12 -V # Python 3.12.10

# ----- 2026/12/06 ----------------
uv self version # uv 0.13.13 (f213d1e48 2026-12-04 x86_64-pc-windows-msvc)
uv self update
~~~

#### Docker ####

[hub gitlab ce](https://hub.docker.com/r/gitlab/gitlab-ce/)
[gitlab](https://docs.gitlab.com/ee/install/docker.html#install-gitlab-using-docker-engine)
[hub redmine](https://hub.docker.com/_/redmine)
[hub apache/airflow](https://hub.docker.com/r/apache/airflow)
[jupyter/datascience-notebook](https://jupyter-docker-stacks.readthedocs.io/en/latest/using/selecting.html#jupyter-datascience-notebook)
[hub centos](https://hub.docker.com/_/centos/)
[hub ubuntu](https://hub.docker.com/_/ubuntu)
[hub alpine](https://hub.docker.com/_/alpine)
[hub debian](https://hub.docker.com/_/debian)
[hub kaggle/python](https://hub.docker.com/r/kaggle/python)
[github pgvector](https://github.com/pgvector/pgvector?tab=readme-ov-file#docker)
[hub pgvector](https://hub.docker.com/r/pgvector/pgvector/tags)
[Nvdia TensorFlow](https://catalog.ngc.nvidia.com/orgs/nvidia/containers/tensorflow)
[NGC Catalog User Guide](https://docs.nvidia.com/ngc/gpu-cloud/ngc-catalog-user-guide/index.html)

~~~powershell
# ----- 2026/12/06 ----------------
* Docker Desktop 4.101.0
~~~

~~~powershell
# 開発環境共有ネット
docker network create --driver=bridge application_net
~~~

~~~powershell
# https://quay.io/repository/jupyter/datascience-notebook?tab=tags
# ----- 2026/12/06 ----------------
docker pull quay.io/jupyter/datascience-notebook:2026-12-03
$work_folder="E:\project\datascience\train\LearnPython\data_science\datascience-notebook"
docker run -it --network application_net --name my_data_science_notebook_v20261206 -p 8888:8888 -v ${work_folder}:/home/jovyan/work quay.io/jupyter/datascience-notebook:2026-12-03

# コンテナ停止・起動
docker stop my_data_science_notebook_v20261206
docker start my_data_science_notebook_v20261206

# コンテナ接続とライブラリインストール（イメージ変更しない前提、docker停止の時には消える）
docker exec -it my_data_science_notebook_v20261206 /bin/bash # default user: jovyan
docker exec -it --user root my_data_science_notebook_v20261206 /bin/bash # default user: root
apt update
apt install graphviz
~~~

~~~powershell
# https://quay.io/repository/jupyter/tensorflow-notebook?tab=tags
# ----- 2026/12/06 ----------------
docker pull quay.io/jupyter/tensorflow-notebook:cuda-tensorflow-2.22.0
~~~

~~~powershell
# https://hub.docker.com/r/gitlab/gitlab-ce/
# ----- 2026/12/06 ----------------
docker pull gitlab/gitlab-ce:19.5.9-ce.0
~~~

~~~powershell
# https://hub.docker.com/r/pgvector/pgvector
# ----- 2026/12/06 ----------------
docker pull pgvector/pgvector:0.8.7-pg19-trixie
docker run -it --network application_net -e POSTGRES_USER=test_u -e POSTGRES_PASSWORD=test_p -e POSTGRES_DB=test_db --name test_pgvector_db -p 5432:5432 --mount type=bind,source=E:\tool\postgresql_dir\for_docker_postgresql16_pgvector,target=/var/lib/postgresql/ pgvector/pgvector:0.8.7-pg19-trixie
~~~

~~~sql
CREATE EXTENSION vector;
CREATE TABLE items (id bigserial PRIMARY KEY, embedding vector(3));
INSERT INTO items (embedding) VALUES ('[1,2,3]'), ('[4,5,6]');
SELECT * FROM items ORDER BY embedding <-> '[3,1,2]' LIMIT 5;
~~~

~~~powershell
# https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/release-notes-image?hl=ja
# https://console.cloud.google.com/artifacts/docker/workbench-images/us/gcr.io/workbench-container-2606
# ----- 2026/12/06 ----------------
docker pull gcr.io/workbench-images/workbench-container-2606:workbench-containers.wbi-container-2606-release_20261201.00_p0
~~~

#### IDE ####

* Antigravity
* VS Code
* Visual Studio Community 2026

### 開発環境 WSL2 ###

~~~powershell
# ----- 2026/12/06 ----------------
wsl -l -v # インストール済み
#  NAME              STATE           VERSION
#* Ubuntu-24.04      Running         2
#  Ubuntu            Stopped         2
#  docker-desktop    Running         2
wsl -l -o # オンラインで利用可能なものを確認
# OracleLinux_9_5                 Oracle Linux 9.5
# SUSE-Linux-Enterprise-16.1      SUSE Linux Enterprise 16.1
# Ubuntu-26.04                    Ubuntu 26.04 LTS
# Debian                          Debian GNU/Linux
wsl.exe --install -d <Distribution Name>
wsl --status
# 既定のディストリビューション: Ubuntu-24.04
# 既定のバージョン: 2
wsl --version # 3.0.5.0
wsl --help
wsl --user <Username>
<DistributionName> config --default-user <Username>

wsl --set-default <Distribution Name>
wsl ~ # ディレクトリをホームに変更する
cd ~

wsl --update
~~~

#### 環境設定 LLM ####

* vllm

~~~bash
# ----- 2025/07/15 ----------------
sudo apt update
# https://launchpad.net/~deadsnakes
sudo add-apt-repository ppa:deadsnakes/ppa -y
sudo apt install python3.12-full
sudo apt install python3.12-dev # Python.h: No such file or directory エラー対応

cd /mnt/e/tool/python_for_wsl2_vllm
python3.12 -m venv .venv
. .venv/bin/activate
pip install --upgrade pip
pip install --upgrade uv
# pip install vllm --extra-index-url https://download.pytorch.org/whl/cu128 # vllm-0.9.0.1
uv pip install vllm --torch-backend=cu128
uv add 'apache-beam[gcp]' # apache-beam-2.66.0
uv add pytest pytest-cov # pytest-8.4.1 pytest-cov-6.2.1
# pip freeze > requirements.txt
vllm --help

# vLLM Sample 1
#   terminal 1
vllm serve Qwen/Qwen2.5-1.5B-Instruct
#   terminal 2
curl http://localhost:8000/v1/models
curl http://localhost:8000/v1/completions \
    -H "Content-Type: application/json" \
    -d '{
        "model": "Qwen/Qwen2.5-1.5B-Instruct",
        "prompt": "San Francisco is a",
        "max_tokens": 7,
        "temperature": 0
    }'

# vLLM Sample 2: https://github.com/vllm-project/vllm/blob/main/examples/offline_inference/basic/basic.py

# transformers
python -c "from transformers import pipeline; print(pipeline('sentiment-analysis')('we love you'))"

deactivate
~~~

* llama
  * [Required] WSL2 CUDA Toolkit
    * [2025/07/18] [WSL2 CUDA Toolkit Ubuntu](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=WSL-Ubuntu&target_version=2.0&target_type=deb_local)

~~~bash
wget https://developer.download.nvidia.com/compute/cuda/repos/wsl-ubuntu/x86_64/cuda-wsl-ubuntu.pin
sudo mv cuda-wsl-ubuntu.pin /etc/apt/preferences.d/cuda-repository-pin-600
wget https://developer.download.nvidia.com/compute/cuda/12.9.1/local_installers/cuda-repo-wsl-ubuntu-12-9-local_12.9.1-1_amd64.deb
sudo dpkg -i cuda-repo-wsl-ubuntu-12-9-local_12.9.1-1_amd64.deb
sudo cp /var/cuda-repo-wsl-ubuntu-12-9-local/cuda-*-keyring.gpg /usr/share/keyrings/
sudo apt-get update
sudo apt-get -y install cuda-toolkit-12-9
# cat /var/lib/apt/lists/*cuda*Packages | grep "Package:" | grep cudart

# 2025/07/18
python3.12 -m venv .venv
uv init
. .venv/bin/activate
#CMAKE_ARGS='-DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES="89"' uv add llama-cpp-python
#-- Unable to find cudart library.
#-- Could NOT find CUDAToolkit (missing: CUDA_CUDART) (found version "12.9.86")
CUDACXX=/usr/local/cuda-12.9/bin/nvcc CMAKE_ARGS='-DGGML_CUDA=ON -DCUDA_PATH=/usr/local/cuda-12.9 -DCUDAToolkit_ROOT=/usr/local/cuda-12.9' uv add llama-cpp-python
uv add langchain
uv add langchain-community
~~~

* streamlit
  * [streamlit](https://docs.streamlit.io/)
    * Cloud Shell で直接起動の時に --server.enableCORS=false オプションをつけると画面が表示できる
* fastapi
  * [fastapi](https://github.com/fastapi/fastapi)

#### 環境設定 for Google Cloud ####

[Terraform](https://developer.hashicorp.com/terraform/install?product_intent=terraform)

~~~bash
gcloud auth login
gcloud auth application-default login --no-launch-browser
# ----- 2026/12/06 ----------------
# https://developer.hashicorp.com/terraform/install
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform
terraform --version # Terraform v1.17.3
~~~

### 開発環境 Docker ###

#### Docker Desktop ####

* [Install Docker Desktop on Windows](https://docs.docker.com/desktop/setup/install/windows-install/)

#### 環境設定 ####

[Docker Model Runner](https://docs.docker.com/ai/model-runner/)
[Docker MCP Catalog and Toolkit](https://docs.docker.com/ai/mcp-catalog-and-toolkit/)

* vLLM
  * [Using Docker](https://docs.vllm.ai/en/latest/deployment/docker.html#use-vllms-official-docker-image)
  * [Docker Hub](https://hub.docker.com/r/vllm/vllm-openai/tags)

~~~powershell
# https://hub.docker.com/r/vllm/vllm-openai/tags
docker pull vllm/vllm-openai:cu134-nightly
$HUGGING_FACE_HUB_TOKEN=$(Get-Content E:\project\docker_volume\vllm-storage\huggingface\token.txt)
# 再利用しない場合は --rm
docker run -it --name=vllm-worker-mistralai-Mistral-7B --runtime=nvidia --gpus=all -p 8001:8000 --ipc=host --mount type=bind,src=E:\project\docker_volume\vllm-storage\huggingface,dst=/root/.cache/huggingface --env "HUGGING_FACE_HUB_TOKEN=$HUGGING_FACE_HUB_TOKEN" vllm/vllm-openai:cu134-nightly --model mistralai/Mistral-7B-v0.1
~~~

* datascience
  * [Jupyter Docker Stacks](https://jupyter-docker-stacks.readthedocs.io/en/latest/index.html)
  * [Selecting an Image](https://jupyter-docker-stacks.readthedocs.io/en/latest/using/selecting.html)
    * [Image Repo list](https://quay.io/organization/jupyter)

~~~powershell
docker pull quay.io/jupyter/datascience-notebook:2026-10-12
docker run -it -p 8888:8888 --mount type=bind,src=E:\project\datascience\train\LearnPython\data_science\datascience-notebook,dst=/home/jovyan/work quay.io/jupyter/datascience-notebook:2026-10-12
~~~

* tensorflow
  * [Selecting an Image](https://jupyter-docker-stacks.readthedocs.io/en/latest/using/selecting.html)
    * [Image Repo list](https://quay.io/organization/jupyter)

~~~powershell
docker pull quay.io/jupyter/tensorflow-notebook:cuda-2026-10-12
docker run -it --runtime=nvidia --gpus=all --name=tensorflow-worker -p 8888:8888 --mount type=bind,src=E:\project\docker_volume\tensorflow-notebook-storage,dst=/home/jovyan/work quay.io/jupyter/tensorflow-notebook:cuda-2026-10-12
~~~

## other main tools ##

* Unreal Engine
* [Blender](https://www.blender.org/download/)
  * [2026/12/06]  5.3.0
* [Wireshark](https://www.wireshark.org/download.html)
  * [2026/12/06]  5.0.0 x64
* [owasp zap](https://www.zaproxy.org/download/)
  * [2026/12/06] ZAP 2.17.1
* [DBeaver](https://dbeaver.io/download/)
  * [2026/12/06] 26.3.0
* [Graphviz](https://graphviz.org/)
  * [2026/12/06] Graphviz-16.1.2-win64
* GitHub Desktop
  * [2026/12/06] Version 3.7.2 (x64)
* [CMake](https://cmake.org/download/)
  * [2026/12/06] cmake-4.5.1-windows-x86_64
* [OpenCV](https://docs.opencv.org/4.x/d3/d52/tutorial_windows_install.html)
  * [2026/12/06] 5.1.0
* [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads)
  * [2026/12/06] 13.5.0
* [Drawio](https://www.drawio.com/)[download](https://github.com/jgraph/drawio-desktop/releases)
  * [2026/12/06] 32.8.0
* [Comfy Desktop](https://docs.comfy.org/ja/installation/desktop/windows)
  * [2026/12/06] v0.47.3

~~~powershell
# PATHに追加
# '%CUDA_PATH%;%JAVA_HOME%\bin;%GRADLE_HOME%\bin;%GRAPHVIZ_HOME%\bin;%USERPROFILE%\go\bin'

# Nvidia
nvidia-smi # NVIDIA-SMI 610.88                 KMD Version: 610.88        CUDA UMD Version: 13.3
nvcc -V # Cuda compilation tools, release 13.4, V13.4.92

# gcloud CLI
gcloud components update

# git
git update-git-for-windows # curl: (43) A libcurl function was given a bad argument
git version # git version 2.51.2.windows.1
~~~
