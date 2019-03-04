![](https://static.gamedistribution.com/wiki/TiysCcT.png)

[![GitHub version](https://img.shields.io/badge/version-1.0.0-green.svg)](https://github.com/GameDistribution/gd-sdk-unity/)
[![license](https://img.shields.io/github/license/mashape/apistatus.svg)](https://github.com/GameDistribution/gd-sdk-unity/blob/master/LICENSE)

# Gamedistribution.com Unity HTML5 SDK plugin
This is the documentation of the "Gamedistribution.com Unity HTML5 SDK plugin" project for adding the SDK within your <strong>Unity WebGL</strong> game.

Gamedistribution.com is the biggest broker of high quality, cross-platform games. We connect the best game developers to the biggest publishers.

Running into any issues? 

Check out the F.A.Q. within the Wiki of the github repository before mailing to support@gamedistribution.com.

## Implementation within games

 1. Download and import the .unitypackage into your game (download [here](https://github.com/GameDistribution/gd-sdk-unity/raw/master/GameDistribution_Unity.unitypackage)).
![](https://static.gamedistribution.com/wiki/GlfyZ3R.png)
![](https://static.gamedistribution.com/wiki/xIF3Ce2.png)
 1. Drag the prefab "GameDistribution" into your scene.
![](https://static.gamedistribution.com/wiki/gws3xyQ.png)
 1. Copy your GAME_KEY and USER_ID (<-deprecated) in your GameDistribution developer's control panel (in the 'Upload' tab), at <a href="https://developer.gamedistribution.com" target="_blank">developer.gamedistribution.com</a>
![](https://static.gamedistribution.com/wiki/Zvkkaek.png)
 1. Open the prefab and replace the GAME_KEY and USER_ID (<- deprecated) values with your own keys.
![](https://static.gamedistribution.com/wiki/1Ekjy2N.png)
 1. Use GameDistribution.Instance.ShowAd() to show an advertisement.
![](https://static.gamedistribution.com/wiki/czTCVIS.png)
 1. Make use of the events `GameDistribution.OnResumeGame` and `GameDistribution.OnPauseGame` for resuming/pausing your game in between ads.


### Example:

```
public class ExampleClass: MonoBehaviour {
	void Awake()
	{
	  GameDistribution.OnResumeGame += ResumeGame;
	  GameDistribution.OnPauseGame += PauseGame;
	}
	
	void OnDestroy()
	{
	  GameDistribution.OnResumeGame -= ResumeGame;
	  GameDistribution.OnPauseGame -= PauseGame;
	}

	public void ResumeGame()
	{
	  // RESUME MY GAME
	}

	public void PauseGame()
	{
	  // PAUSE MY GAME
	}

	public void ShowAd()
	{
	  GameDistribution.Instance.ShowAd();	
	}
}
```
