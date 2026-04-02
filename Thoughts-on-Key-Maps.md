# Key Map Research

Sources:
- [r/vim: What is the Best Leader Key](https://old.reddit.com/r/vim/comments/hy3yma/what_is_the_best_leader_key/)
- `:help map-which-keys`
- [Clever-F Plugin](https://github.com/rhysd/clever-f.vim)
- [Flit.nvim Plugin](https://github.com/ggandor/flit.nvim)
- [Nvim-Lspconfig Key Maps](https://github.com/neovim/nvim-lspconfig/?tab=readme-ov-file#suggested-configuration)
- [Hawtkeys.nvim for Key Map Analysis](https://github.com/tris203/hawtkeys.nvim)

The r/vim thread mentions several possibilities: `space`, `comma ,`, `semi-colon ;`, `g`, `backslash \`. There were more mentioned but the others didn't interest me.

I like the idea of using three keys to `namespace` key maps: `space`, `comma` and `backslash` from [here](https://old.reddit.com/r/vim/comments/hy3yma/what_is_the_best_leader_key/fzdrjsy/). Colon `:` is sort of an option as well if you use custom commands with short names, though the commands/maps won't be available in which-key.nvim.

With the use of `clever-f.vim` or `flit.nvim`, `comma` becomes available without compromise.

`hawtkeys.nvim` apparently tries to wrap this type of effort into a plugin. I haven't used it yet but will soon™️.

## Thoughts So Far

I like having things I use with high frequency mapped to `space` with 2 keys max.

`comma` for often used maps, up to 4 keys max. Most key maps here.

`backslash` for rarely used maps or to simplify/shorten the `comma` key maps. `backslash` **is** annoying since it is not near the home row.

`g` is a bit busy, but there is space for more maps if they make sense.

I'm torn at the moment on mnemonics for the key maps. Listing options here for future reference.

`space`:

- first key of subject ex: `<space>f` for `:Telescope find_files`
- first key of action ex:`<space>o` for `Open` for `:Telescope find_files`
- first uppercase key of plugin name if it has a (mostly) singular goal ex: `<space>D` for `:DiffviewOpen`

`comma` & `backslash`:

- only keys to describe action ex: `,sc` for `Show Commands` for `:Telescope commands`
- same as above but using caps: `,Sc` for `Show Commands` for `:Telescope commands`
- first key of plugin name + additional keys to describe action ex: `\tcs` for `:Telescope commands` & `\tch` for `:Telescope command_history`
- same as above but using caps: `\Tcs` for `:Telescope commands` & `\Tch` for `:Telescope command_history`

### Possible Verbs

- Alter
- Analyze
- Add
- Append
- Begin
- Browse
- Change
- Check
- Clone
- Close
- Commit
- Copy
- Create
- Disable
- Delete
- Edit
- Enable
- Explode (ala PHP)
- Explore
- Extract
- Fetch
- Find
- Format
- Generate
- Get
- Go to
- Grep
- Hide
- Identify
- Ignore
- Import
- Include
- Increase
- Indent
- Init
- Inject
- Insert
- Inspect
- Install
- Invert
- Invoke
- Join
- Kick
- Kill
- Lint
- List
- Make
- Merge
- Navigate
- Negate
- Nest
- Nip
- Notarize
- Note
- Notify
- Nudge
- Nullify
- Number
- Open
- Overwrite
- Paste
- Pipe
- Pull
- Push
- Quantify
- Query
- Queue
- Quit
- Read
- Redirect
- Remove
- Retrieve
- Save
- Search
- Separate
- Set
- Show
- Split
- Start
- Stash
- Store
- Surround
- Tag
- Tail
- Tar
- Terminate
- Test
- Throttle
- Throw
- Tidy
- Time
- Touch
- Trace
- Train
- Transfer
- Translate
- Transmit
- Trigger
- Trim
- Truncate
- Update
- View
- Wake
- Walk
- Warn
- Watch
- Wipe
- Wire
- Wrap
- Write
- Xerox
- Yank
- Yell
- Yield
- Zap
- Zero
- Zip
- Zoom
