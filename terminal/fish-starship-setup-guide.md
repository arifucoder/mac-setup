# Fish Shell + Starship Prompt — সম্পূর্ণ Setup গাইড (macOS)

> Homebrew দিয়ে fish shell install, default shell হিসেবে সেট করা, এবং Starship দিয়ে সুন্দর prompt বসানো — পুরো প্রক্রিয়া এক জায়গায়।

---

## ধাপ ১: Homebrew আছে কিনা check করুন

```bash
brew --version
```

না থাকলে আগে install করুন:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

---

## ধাপ ২: Fish install করুন

```bash
brew install fish
```

---

## ধাপ ৩: Fish-কে allowed shell list-এ যোগ করুন

Install হওয়ার পর path বের করুন:

```bash
which fish
```

সাধারণত Apple Silicon Mac-এ `/opt/homebrew/bin/fish`, Intel Mac-এ `/usr/local/bin/fish` দেখাবে। এরপর সেই path `/etc/shells`-এ যোগ করুন:

```bash
echo /opt/homebrew/bin/fish | sudo tee -a /etc/shells
```

---

## ধাপ ৪: শুধু try করে দেখতে চাইলে (default না বদলে)

```bash
fish        # fish shell-এ ঢুকুন
exit        # zsh-এ ফিরে আসুন
```

এভাবে ঝুঁকি ছাড়াই fish test করা যায়।

---

## ধাপ ৫: Fish-কে default shell বানান (পছন্দ হলে)

```bash
chsh -s $(which fish)
```

Terminal বন্ধ করে নতুন window খুললেই fish default হয়ে যাবে।

**আগের shell-এ ফিরতে চাইলে:**

```bash
chsh -s /bin/zsh
```

---

## ধাপ ৬: Starship install করুন (সুন্দর prompt-এর জন্য)

Starship একই prompt zsh, fish, bash — সব shell-এ কাজ করে, তাই shell বদলালেও দেখতে একই রকম থাকবে।

```bash
brew install starship
```

---

## ধাপ ৭: Fish-এর config-এ Starship যোগ করুন

```fish
echo 'starship init fish | source' >> ~/.config/fish/config.fish
```

এরপর নতুন করে shell চালু করুন:

```fish
exec fish
```

**Verify করুন:**

```fish
starship --version
```

---

## (Optional) zsh-এও Starship ব্যবহার করতে চাইলে

```bash
echo 'eval "$(starship init zsh)"' >> ~/.zshrc
source ~/.zshrc
```

এতে zsh আর fish — দুই shell-এই একই সুন্দর prompt থাকবে।

---

## ধাপ ৮: Icon/Symbol ঠিকভাবে দেখতে Nerd Font বসান

Starship-এর default preset-এ কিছু icon থাকে, যেগুলো সাধারণ font-এ ভাঙা বাক্সের মতো দেখায়। এজন্য একটা **Nerd Font** লাগবে:

```bash
brew install --cask font-fira-code-nerd-font
```

Install হওয়ার পর:
1. Terminal app খুলুন → **Settings/Preferences**
2. Font বদলে **"FiraCode Nerd Font"** সেট করুন

---

## ধাপ ৯ (Optional): Preset theme apply করা

Starship-এর রেডিমেড preset ব্যবহার করতে পারেন:

```fish
starship preset nerd-font-symbols -o ~/.config/starship.toml
```

অন্য preset দেখতে:

```bash
starship preset --list
```

---

## দ্রুত রেফারেন্স

```bash
# Fish install ও সেটআপ
brew install fish                                    # install
which fish                                            # path বের করা
echo $(which fish) | sudo tee -a /etc/shells          # allowed shell-এ যোগ
fish                                                   # try করা (ঝুঁকিহীন)
exit                                                    # zsh-এ ফেরা
chsh -s $(which fish)                                 # default বানানো
chsh -s /bin/zsh                                       # zsh-এ ফিরে যাওয়া

# Starship prompt
brew install starship                                             # install
echo 'starship init fish | source' >> ~/.config/fish/config.fish  # fish config
echo 'eval "$(starship init zsh)"' >> ~/.zshrc                    # zsh config (optional)
exec fish                                                          # reload
starship --version                                                 # verify

# Nerd Font (icon-এর জন্য)
brew install --cask font-fira-code-nerd-font

# Preset theme
starship preset nerd-font-symbols -o ~/.config/starship.toml
starship preset --list


---
```

## সাধারণ সমস্যা

| সমস্যা | সমাধান |
|---|---|
| Prompt-এ বাক্সের মতো চিহ্ন দেখাচ্ছে | Nerd Font install করে terminal-এ set করুন |
| Fish-এ পুরোনো bash/zsh script কাজ করছে না | Fish-এর syntax আলাদা — `config.fish`-এ নতুন করে লিখতে হবে |
| Starship init করার পরও prompt বদলায়নি | নতুন terminal window খুলুন বা `exec fish` চালান |
| Fish আর ভালো লাগছে না | `chsh -s /bin/zsh` চালিয়ে zsh-এ ফিরে যান |


------------------------------------------------------------
-------------------------------------------------------------


# Starship Prompt Customization (fish shell — macOS)

## ১. Terminal-এর উপরের খালি জায়গা remove করা

Starship ডিফল্টভাবে প্রতিটা prompt-এর আগে একটা খালি লাইন ছাপে। এটা বন্ধ করতে `add_newline = false` setting-টা config ফাইলের **একদম উপরে** (কোনো `[section]`-এর আগে) থাকতে হয়।

নিচের snippet-টা নিরাপদ — আগে চেক করে, তারপর প্রয়োজন অনুযায়ী কাজ করে:

```fish
mkdir -p ~/.config
touch ~/.config/starship.toml

if grep -q '^add_newline' ~/.config/starship.toml
    # লাইনটা আগে থেকে থাকলে সেটাকে false করে দেয়
    sed -i '' 's/^add_newline.*/add_newline = false/' ~/.config/starship.toml
else
    # না থাকলে ফাইলের একদম উপরে নতুন করে বসায়
    printf 'add_newline = false\n' | cat - ~/.config/starship.toml > /tmp/starship.toml; and mv /tmp/starship.toml ~/.config/starship.toml
end
```

> **নোট:** যদি কখনো `add_newline` কোনো `[section]`-এর ভেতরে আটকে যায় (Starship "Unknown key" warning দেবে), তাহলে `grep -n 'add_newline' ~/.config/starship.toml` দিয়ে লাইন নম্বর দেখে হাতে ঠিক করতে হবে।

**বোনাস:** macOS-এর "Last login: ..." লাইনটাও বন্ধ করতে:

```fish
touch ~/.hushlogin
```

---

## ২. Terminal-এ prompt icon পরিবর্তন করা

Prompt-এর `❯` চিহ্নটা Starship-এর `[character]` section দিয়ে control হয়।

**ধাপ ১ — প্রথমে চেক করুন `[character]` section আগে থেকে আছে কিনা:**

```fish
grep -n '\[character\]' ~/.config/starship.toml
```

**ধাপ ২ (ক) — যদি না থাকে**, ফাইলের শেষে যোগ করুন:

```fish
printf '\n[character]\nsuccess_symbol = "[➜](bold green)"\nerror_symbol = "[➜](bold red)"\n' >> ~/.config/starship.toml
```

**ধাপ ২ (খ) — যদি আগে থেকে থাকে**, `nano` দিয়ে খুলে হাতে edit করুন:

```fish
nano ~/.config/starship.toml
```

সেখানে `[character]` section-টা এমন করে দিন:

```toml
[character]
success_symbol = "[➜](bold green)"   # কমান্ড সফল হলে সবুজ ➜
error_symbol = "[➜](bold red)"       # error হলে লাল ➜
```

সেভ করতে: `Ctrl+O` → `Enter` → `Ctrl+X`, তারপর নতুন terminal খুলুন।

### আরও কিছু icon অপশন

| Icon | বর্ণনা |
|------|--------|
| `➜` | মোটা arrow (oh-my-zsh স্টাইল) — extra font লাগে না |
| `→` | সরু arrow |
| `▶` | ত্রিভুজ |
| `❯❯` | ডাবল chevron |
| `λ` | lambda |
| `$` | ক্লাসিক |

### Nerd Font icon চাইলে

একদম মোটা/filled special icon (যেমন ``, ``) ব্যবহার করতে **Nerd Font** লাগবে:

```fish
brew install --cask font-jetbrains-mono-nerd-font
```

তারপর: **Terminal → Settings → Profiles → Text → Font → JetBrainsMono Nerd Font** সিলেক্ট করুন।