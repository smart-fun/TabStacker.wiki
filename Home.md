Welcome to the TabStacker wiki!

## Display 1st fragment when clicking on Tab again ##

One possible behaviour for your application is to switch to a stack when you click to a tab, and unstack all but 1st fragment when you click on the same tab again. This is possible to achieve since **version 1.0.2**, using **popToTop(boolean instant)**. The instant parameter is used to unstack all instantly instead of using the out animations that you may have configured.

```java

private void onClickOnTab(String tabName) {

    if (mTabStacker.getCurrentTabName().equals(tabName)) {  // The user clicked again on the current stack
        mTabStacker.popToTop(true);  // Pop all but 1st fragment instantly
    } else if (!mTabStacker.switchToTab(tabName)) {    // else tries to switch to the TAB STACK
        // no fragment yet on this stack -> push the 1st fragment of the stack
        MyFragment fragment = MyFragment.createInstance(some parameters if necessary);
        mTabStacker.replaceFragment(fragment, null);  // no animation
    }

}

```

## Migrate to Support Fragments ##

Tab Stacker uses **Support Fragments**. It is recommended to always use Support Fragments as they are compatible with older devices, and the last bugs are fixed for all devices.

If your project does not use the Support Fragments, the first thing to do is to add the dependency in your app build.gradle file. If you already include appcompat-v4 library you don't need this.

```xml
dependencies {
    compile 'com.android.support:support-fragment:25.1.0'
}
```

Then your Activity must inherit from FragmentActivity

```java
import android.support.v4.app.FragmentActivity;
```
Replace any getFragmentManager() in your activities with get**Support**FragmentManager()