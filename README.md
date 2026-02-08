# 🐚 Install Zsh on Ubuntu (Step by Step)

A **step-by-step guide** to install and configure **Zsh on Ubuntu** with  
**Oh My Zsh**, **autocomplete**, **autosuggestions**, and **syntax highlighting**.

Perfect for **beginners**, **developers**, **sysadmins**, and **VPS users**.

---

## 📌 Requirements
- Ubuntu 20.04 / 22.04 / 24.04
- Internet connection
- Sudo privileges

---

## 1️⃣ Update the system
```bash
sudo apt update && sudo apt upgrade -y
```

## 2️⃣ Install Zsh
```bash
sudo apt install zsh -y
```
Check the installation:
```bash
zsh --version
```
## 3️⃣ Set Zsh as the default shell
```bash
chsh -s /usr/bin/zsh
```
⚠️ Logout and login are required after this command.
Verify:
```bash
echo $SHELL
```
Correct output:
```bash
/usr/bin/zsh
```

##4️⃣ Install Oh My Zsh
Oh My Zsh provides:
- plugin management
- advanced autocomplete
- themes

```bash
sudo apt install git curl -y
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```
When asked:

```bash
Do you want to change your default shell to zsh?
```
👉 Type Y

##5️⃣ Plugin: Autosuggestions
Shows command suggestions while typing.
```bash
git clone https://github.com/zsh-users/zsh-autosuggestions \
${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
```
##6️⃣ Plugin: Syntax Highlighting
Highlights commands:
- green = valid
- red = error

```bash
git clone https://github.com/zsh-users/zsh-syntax-highlighting \
${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```

## 7️⃣ Enable the plugins
Open the configuration file:
```bash
nano ~/.zshrc
```
Find
```bash
plugins=(git)
```
Replace with:
```bash
plugins=(
  git
  zsh-autosuggestions
  zsh-syntax-highlighting
)
```
Save and reload:
```bash
source ~/.zshrc
```

## 8️⃣ Final test
Type
```bash
sudo apt ins
```
- ✔ autocomplete suggestions
- ✔ syntax highlighting
- ✔ smart command completion with `TAB`

## ✅ Final result
- Zsh enabled
- Oh My Zsh installed
- Advanced autocomplete
- Autosuggestions
- Syntax highlighting


## 🔐 Root User Configuration (Optional)

If you want to use the **same Zsh setup for the root user**, follow these steps.

### 1️⃣ Switch to root
```bash
sudo -i
```
## 2️⃣ Install required packages for root
```bash
apt install zsh git curl -y
```
## 3️⃣ Set Zsh as root default shell
```bash
chsh -s /usr/bin/zsh root
```
Exit and re-enter root:
```bash
exit
sudo -i
```
Verify:
```bash
echo $SHELL
```
Expected output:
```bash
/usr/bin/zsh
```
## 4️⃣ Install Oh My Zsh for root
```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```
Accept the default options.

## 5️⃣ Install Powerlevel10k (optional)
```bash
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git \
/root/.oh-my-zsh/custom/themes/powerlevel10k
```
Edit root configuration:
```bash
nano /root/.zshrc
```
Set the theme:
```bash
ZSH_THEME="powerlevel10k/powerlevel10k"
```
Reload:
```bash
source /root/.zshrc
```
## 6️⃣ Copy the same user configuration (recommended)
To keep the exact same prompt and style:
```bash
cp /home/USERNAME/.p10k.zsh /root/.p10k.zsh
```
Edit root config:
```bash
nano /root/.zshrc
```
Make sure this line exists:
```bash
[[ -f ~/.p10k.zsh ]] && source ~/.p10k.zsh
```
## 7️⃣ Copy plugins (autosuggestions & highlighting)
```bash
cp -r /home/USERNAME/.oh-my-zsh/custom/plugins/zsh-autosuggestions \
/root/.oh-my-zsh/custom/plugins/

cp -r /home/USERNAME/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting \
/root/.oh-my-zsh/custom/plugins/
```
Enable them in `/root/.zshrc`:
```bash
plugins=(
  git
  zsh-autosuggestions
  zsh-syntax-highlighting
)
```
Reload:
```bash
source /root/.zshrc
```
## ✅ Result
Root will now use:
- Zsh as default shell
- Oh My Zsh
- Optional Powerlevel10k theme
- Same plugins and autocomplete features
