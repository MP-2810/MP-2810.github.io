1. **shell：** fish
2. **terminal：** kitty
3. **显示服务器协议：** wayland + xwayland （考虑wayback中）
4. **登录守护程序：**  无（修改fish的配置文件自启start-hyprland即可）
5. **图形库：** gtk3 gtk4 qt5-base qt6-base（Qt 程序另需 qt5-wayland / qt6-wayland，Hyprland 本身不依赖 Qt）
6. **身份验证守护进程：** hyprpolkitagent
7. **应用程序启动器：** fuzzel
8. **系统信息获取工具：** fastfetch
9. **文本编辑器：** vim & neovim
10. **锁屏组件：** hyprlock（未装 hypridle，暂无自动锁屏与熄屏）
11. **状态栏（面板）：** waybar
12. **输入法：** fcitx5（rime 雾凇拼音）
13. **TUI文件资源管理器：** yazi
14. **GUI文件资源管理器：** thunar
15. **图片查看工具GUI：** gradia | tensaku
16. **视频查看工具：** VLC（mpv 作备用）
17. **图片缩略图功能：** tumbler
18. **视频缩略图功能：** ffmpegthumbnailer
19. **PDF缩略图功能：** poppler-glib
20. **U盘及其他硬盘检测工具：** gvfs-smb + gvfs-mtp
21. **压缩解压缩软件：** file-roller
22. **右键菜单解压缩功能：** thunar-archive-plugin
23. **壁纸引擎及其GUI：** awww + waypaper（backend = awww）｜papyrus-wallpaper
24. **音乐播放工具：** go-musicfox | Folia
25. **多显示器管理工具：** nwg-displays
26. **屏幕光标工具：** libxcursor(默认) + hyprcursor
27. **音量调节GUI：** pavucontrol
28. **亮度调节工具：** brightnessctl
29. **截图、坐标选取工具：** mark-shot（底层 grim + slurp）
30. **剪切板：** copyq
31. **磁盘管理TUI工具：** btop
32. **通知守护进程：** mako
33. **网络托盘：** nm-applet
34. **蓝牙托盘：** blueman-applet
35. **代理客户端：** v2rayN