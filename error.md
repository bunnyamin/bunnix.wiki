Errors that for the moment cannot be categorized to a specific article.

| error | cause | consequence | remedy
| ----- | ----- | ----------- | ------
| Application using `Qt5` is missing icons. | | | Install `qt5ct` and before running the application `export QT_QPA_PLATFORMTHEME=qt5ct`. Run qt5ct to customize style.
| `org.freedesktop.DBus.Error.ServiceUnknown` | | | Ensure user `root` has permission `755` on root `/`.
| `The name org.kde.kuiserver was not provided by any .service files` | | | Ensure user `root` has permission `755` on root `/`.
