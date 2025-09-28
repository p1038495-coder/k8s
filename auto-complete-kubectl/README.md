setup steps for `kubectl` autocompletion and aliasing:

---

### ✅ Enabling `kubectl` Autocompletion in **Bash**

#### ▶ 1. Enable autocompletion for the current session

```bash
source <(kubectl completion bash)
```

---

#### ▶ 2. Make autocompletion permanent

Append the following lines to your `~/.bashrc`:

```bash
echo 'source <(kubectl completion bash)' >> ~/.bashrc
echo 'alias k=kubectl' >> ~/.bashrc
echo 'complete -F __start_kubectl k' >> ~/.bashrc
```

---

#### ▶ 3. Reload your shell configuration

```bash
source ~/.bashrc
```


