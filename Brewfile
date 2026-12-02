brew "neovim"
brew "powerlevel10k"
brew "tmux"
brew "zsh-syntax-highlighting"
brew "zsh-autosuggestions"

brew "bat"
brew "difftastic"
brew "fd"
brew "fzf"
brew "gh"
brew "rcm"
brew "ripgrep"
brew "protobuf"
brew "ncdu"

# macOS-only; on Linux (devboxes) these are skipped entirely
if OS.mac?
  tap "cormacrelf/tap"
  brew "cormacrelf/tap/dark-notify"

  tap "nikitabobko/tap"
  cask "nikitabobko/tap/aerospace"

  brew "herdr" if !ENV["USER"].to_s.empty?
end
