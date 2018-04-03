test

```
public override void ViewDidLoad()
{
base.ViewDidLoad();

TransitioningDelegate = new FadeInFadeOutTransitioningDelegate(ViewModel.Duration);
```