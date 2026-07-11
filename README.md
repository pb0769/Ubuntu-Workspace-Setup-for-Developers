# Ubuntu-Workspace-Setup-for-Developers
A complete, one-stop setup guide for configuring Ubuntu 22.04 for Python, C++, AI/ML, and Robotics development.  The ultimate developer workspace configuration for Ubuntu 22.04, covering ROS 2, Docker, AI, and daily CLI tools.  A streamlined checklist to transform a fresh Ubuntu install into a fully-featured development environment.
# The Complete Ubuntu 22.04 Setup Guide: Python, C++, AI & Robotics

## 1. Update the system

```bash
sudo apt update
sudo apt upgrade -y
sudo apt autoremove -y
```

---

## 2. Install Python 3 and development tools

```bash
sudo apt install -y python3 python3-dev python3-pip python3-venv python3-setuptools python3-wheel python3-tk python3-distutils
```

Check versions:

```bash
python3 --version
pip3 --version
```

---

## 3. Upgrade pip

```bash
python3 -m pip install --upgrade pip
```

---

## 4. Install common build tools

```bash
sudo apt install -y build-essential cmake git curl wget unzip zip pkg-config software-properties-common
```

---

## 5. Install ROS 2 Python dependencies

```bash
sudo apt install -y python3-colcon-common-extensions python3-colcon-mixin python3-rosdep python3-vcstool python3-argcomplete python3-empy python3-catkin-pkg python3-lark python3-pytest python3-numpy
```

Initialize rosdep (only once):

```bash
sudo rosdep init
rosdep update
```

---

## 6. Install common Python packages

```bash
pip3 install numpy scipy matplotlib pandas opencv-python jupyter ipython notebook scikit-learn sympy networkx pyyaml requests tqdm psutil
```

---

## 7. Install packages useful for Robotics

```bash
pip3 install transforms3d pyserial filterpy scikit-image pyquaternion
```

---

## 8. Install useful development tools

```bash
sudo apt install -y htop tree neofetch clang clang-format gdb valgrind
```

---

## 9. Install Git (if not already)

```bash
sudo apt install git -y
```

Configure Git:

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

---

## 10. Install VS Code (optional)

```bash
sudo snap install code --classic
```

---

## 11. Install Node.js and npm (optional)

```bash
sudo apt install nodejs npm -y
```

Verify:

```bash
node -v
npm -v
```

---

## 12. Install Java (optional)

```bash
sudo apt install default-jdk -y
```

---

## 13. Install pip packages commonly used for AI/ML (optional)

```bash
pip3 install torch torchvision torchaudio tensorboard seaborn plotly
```

> **Note:** If you plan to use GPU acceleration with PyTorch, install the version that matches your NVIDIA CUDA setup instead of the default CPU build.

---

## 14. Install useful utilities

```bash
sudo apt install -y vim nano net-tools openssh-client openssh-server
```

---

## 15. Install Docker & Docker Compose

```bash
# Add Docker's official GPG key
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources
echo   "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu   $(. /etc/os-release && echo "$VERSION_CODENAME") stable" |   sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update

# Install Docker packages
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Allow running docker without sudo (requires logout/login)
sudo usermod -aG docker $USER
```

---

## 16. Install `uv` (Modern Python Package Manager)

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

---

## 17. Terminal Multiplexer & Shell Upgrades

```bash
# Install tmux and zsh
sudo apt install -y tmux zsh

# Install Oh My Zsh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

---

## 18. Data and API Utilities

```bash
sudo apt install -y jq sqlite3 httpie xclip
```

---

## 19. Verify everything

```bash
python3 --version
pip3 --version
uv --version
git --version
cmake --version
gcc --version
colcon --version
docker --version
tmux -V
zsh --version
```

✅ Python 3  
✅ pip & uv  
✅ build-essential & cmake  
✅ git  
✅ colcon & rosdep  
✅ Docker  
✅ tmux & zsh  
✅ jq & sqlite3  
