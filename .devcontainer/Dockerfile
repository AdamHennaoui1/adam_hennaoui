FROM mcr.microsoft.com/devcontainers/universal:2-linux
# Install the xz-utils package
RUN apt-get update && apt-get install -y xz-utils

# Install Python dependecnies (Flask)
RUN pip install --upgrade pip && \
    pip install flask 

# Install Vue.js globally
RUN npm install -g @vue/cli