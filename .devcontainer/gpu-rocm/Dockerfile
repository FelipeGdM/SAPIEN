# FROM rocm/pytorch:rocm7.1.1_ubuntu24.04_py3.12_pytorch_release_2.10.0

FROM rocm/pytorch:rocm7.1.1_ubuntu22.04_py3.11_pytorch_release_2.10.0

ENV UV_PROJECT_ENVIRONMENT=/opt/venv \
    UV_LINK_MODE=symlink

RUN mkdir -p /workspace \
    && cd /workspace \
    && wget https://developer.download.nvidia.com/compute/cuda/12.1.1/local_installers/cuda_12.1.1_530.30.02_linux.run \
    && sh cuda_12.1.1_530.30.02_linux.run --silent --toolkit --toolkitpath=/workspace/cuda --override \
    && rm -f cuda_12.1.1_530.30.02_linux.run

RUN apt update && DEBIAN_FRONTEND=noninteractive apt install -y \
    clang \
    fish \
    pipx

RUN pipx install cmake==3.26.3 --force

RUN apt update && DEBIAN_FRONTEND=noninteractive apt install -y libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev

# RUN mkdir -p /opt/scale

# WORKDIR /opt/scale

# RUN wget https://pkgs.scale-lang.com/tar/scale-1.6.1-amd64.tar.xz && tar xf scale-1.6.1-amd64.tar.xz

# RUN apt update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
#     bash-completion \
#     build-essential \
#     ca-certificates \
#     cmake \
#     curl \
#     git \
#     htop \
#     libegl1 \
#     libxext6 \
#     libjpeg-dev \
#     libpng-dev  \
#     libvulkan1 \
#     rsync \
#     tmux \
#     unzip \
#     vim \
#     vulkan-tools \
#     wget \
#     xvfb \
#     fish \
#     mesa-vulkan-drivers \
#     ffmpeg \
#     libsm6 \
#     libxext6 \
#     libvulkan-dev \
#     wget \
#     libglvnd-dev \
#     libgl1 \
#     python-is-python3 \
#     && rm -rf /var/lib/apt/lists/*

SHELL ["/usr/bin/fish", "-c"]

RUN chsh -s /usr/bin/fish root

RUN fish_add_path /root/.local/bin

ENV CUDA_PATH=/workspace/cuda PATH="/workspace/cuda/bin:$PATH" LD_LIBRARY_PATH="/workspace/cuda/lib64:$LD_LIBRARY_PATH"

# RUN pip config set global.break-system-packages true

# RUN pip install uv 

# RUN curl -sL https://raw.githubusercontent.com/jorgebucaran/fisher/main/functions/fisher.fish | source && fisher install jorgebucaran/fisher

# RUN fisher install edc/bass


# RUN wget https://pkgs.scale-lang.com/deb/dists/noble/main/binary-all/scale-repos.deb \
#     && sudo apt install -y ./scale-repos.deb \
#     && sudo apt update \
#     && DEBIAN_FRONTEND=noninteractive sudo apt install -y scale

# ADD pyproject.toml .

# ADD uv.lock .

# RUN uv sync --no-install-project --inexact

# # download physx GPU binary via sapien
# RUN python3 -c "exec('import sapien.physx as physx;\ntry:\n  physx.enable_gpu()\nexcept:\n  pass;')"
