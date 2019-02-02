in (FadeScreen.cs)
using UnityEngine.UI;

Public float fadeInTime;

private Image fadePanel;
private Color currentColor = Color.black;

void Start ()
{
  fadePanel = GetComponent<Image>();
}

void Update ()
{
  if (Time.timeSinceLevelLoad < fadeInTime)
  {
    float alphaChange = Time.deltaTime / fadeInTime;
    currentColor.a -= alphaChange;
    fadePanel.color = currentColor;
  }
  else 
  {
    gameObject.SetActive (false);
  }
}

 --- scaling Level BackGround
