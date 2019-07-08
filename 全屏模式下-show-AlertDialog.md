- 正常的创建AlertDialog需要传入一个Context，虽然是Context，但必须传入Activity，否则会报错android.view.WindowManager$BadTokenException: Unable to add window -- token null is not valid; is your activity running? 因为AlertDialog需要依附在一个window上，只有Activity才有window的；
- 要想在全屏模式下展现AlertDialog，需要执行下面几部：
    ```java
     /**
     * dialog需要全屏时调用
     * 1.在 dialog.show() 前调用 {@link SystemBarHelper#focusNotAle(Window)}，dialog会生成新的window，因此调用focusNotAle()先禁止 dialog window 获取焦点
     * 2.然后 dialog.show() 展示 dialog
     * 3.之后调用{@link SystemBarHelper#hideNavigationBar(Window)} 进入沉浸式
     * 4.最后调用{@link SystemBarHelper#clearFocusNotAle(Window)} 将焦点还给dialog所在的window
     */
    AlertDialog dialog = AlertDialog.Builder(activity)...create();
    Window window = dialog.getWindow();
    SystemBarHelper.focusNotAle(window);
    dialog.show();
    SystemBarHelper.hideNavigationBar(window);
    SystemBarHelper.clearFocusNotAle(window);
    ```
- 其中SystemBarHelper中的方法如下所示：
    ```java
    /**
     * 和{@link SystemBarHelper#clearFocusNotAle(Window)} 成对使用
     *
     * @param window
     */
    public static void focusNotAle(Window window) {
        if (null != window) {
            window.setFlags(WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE, WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE);
        }
    }

    public static void clearFocusNotAle(Window window) {
        if (null != window) {
            window.clearFlags(WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE);
        }
    }

    /**
     * 隐藏虚拟栏，进入沉浸式，目前适用于全屏模式下展示dialog
     *
     * @param window
     */
    public static void hideNavigationBar(final Window window) {
        if (null == window) {
            return;
        }
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.KITKAT) {
            int uiOptions = View.SYSTEM_UI_FLAG_LAYOUT_STABLE
                    | View.SYSTEM_UI_FLAG_LAYOUT_HIDE_NAVIGATION
                    | View.SYSTEM_UI_FLAG_HIDE_NAVIGATION
                    | View.SYSTEM_UI_FLAG_IMMERSIVE_STICKY
                    | View.SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN
                    | View.SYSTEM_UI_FLAG_FULLSCREEN;
            window.getDecorView().setSystemUiVisibility(uiOptions);
        }
    }
    ```