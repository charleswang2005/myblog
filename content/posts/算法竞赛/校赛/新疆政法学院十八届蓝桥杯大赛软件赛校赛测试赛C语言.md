---
draft: false
series: 未分类
date: 2026-12-08T00:25:42+08:00
lastmod: 2026-12-09T14:40:42+08:00
title: 新疆政法学院十八届蓝桥杯大赛软件赛校赛测试赛C语言
---
# [A、Hello Lanqiao](https://www.lanqiao.cn/problems/19791/learning/)
```C++
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 100010;
signed main()
{
cout<<"Hello Lanqiao"<<endl;
return 0;
}
```
# [B、团队赛【算法赛】](https://www.lanqiao.cn/problems/20287/learning/)
```C++
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 100010;
signed main()
{
int a,b,c;
cin>>a>>b>>c;
if(a>b+c)
{
cout<<"l"<<endl;
}
else if(b>a+c)
{
cout<<"q"<<endl;
}
else if(c>a+b)
{
cout<<"b"<<endl;
}
else
{
cout<<-1<<endl;
}
return 0;
}
```
# [C、宿舍签到](https://www.lanqiao.cn/problems/21742/learning/)
```C++
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 100010;
signed main()
{
int n,k;
int ans=0;
cin>>n>>k;
while(n>0)
{
n-=k;
ans++;
}
cout<<ans<<endl;
return 0;
}
```
# [D、礼物挑选【算法赛】](https://www.lanqiao.cn/problems/20747/learning/)
```C++
#include <bits/stdc++.h>
using namespace std;
const int N = 100005;
int cnt[N];
#define int long long
signed main()
{
    int n, x;
    cin >> n >> x;
    for (int i = 1; i <= n; i++)
    {
        int a;
        cin >> a;
        cnt[a]++;
    }
    int ans = 0;
    for (int v = 1; v <= n; v++)
    {
        int num = cnt[v];
        if (num > x)
        {
            num = x;
        }
        int sum =v*num;
        if (sum > ans)
        {
            ans = sum;
        }
    }
    cout << ans << endl;
    return 0;
}
```
# [E、懒羊羊字符串](https://www.lanqiao.cn/problems/19787/learning/)
```C++
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 100010;
signed main()
{
  int n;
  cin>>n;
  int ans=0;
  while(n--)
  {
    string s;
    cin>>s;
    if(s[0]!=s[1]&&s[1]==s[2]) ans++;
  }
  cout<<ans<<endl;
    return 0;
}
```
# [F、对角线上的最值](https://www.lanqiao.cn/problems/21025/learning/)
```C++
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 100010;
int a[110][110];
signed main()
{
  int n;
  cin>>n;
  int max=-1,min=10010;
  for(int i=1;i<=n;i++)
  {
    for(int j=1;j<=n;j++)
    {
      cin>>a[i][j];
    }
  }
  for(int i=1;i<=n;i++)
  {
    if(a[i][i]>max) max=a[i][i];
    if(a[i][i]<min) min=a[i][i];
  }
  for(int i=n;i>=1;i--)
  {
    if(a[i][n-i+1]>max) max=a[i][n-i+1];
    if(a[i][n-i+1]<min) min=a[i][n-i+1];
  }
  cout<<max<<' '<<min<<endl;

  return 0;
}
```
# [G、妈妈的菜单](https://www.lanqiao.cn/problems/20681/learning/)
```C++
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 100010;
int a[110][110];
signed main()
{
  int sum=0;
  int t=10;
  while(t--)
  {
    int a;
    cin>>a;
    sum+=a;
    if(sum>=100)
    {
      if(sum-100==100-sum+a)
      {
        cout<<sum<<endl;return 0;
      }
      else if(sum-100>100-sum+a)
      {
        cout<<sum-a<<endl;return 0;
      }
      else
      {
        cout<<sum<<endl;return 0;
      }
    }
  }
  return 0;
}
```
# [H、横竖切蛋糕](https://www.lanqiao.cn/problems/20755/learning/?page=1&first_category_id=1&status=2)
```C++
#include <iostream>
using namespace std;

int main()
{
    int n;
    cin >> n;

    int x = n / 2;
    int y = n - x;

    cout << (x + 1) * (y + 1) << endl;

    return 0;
}
```
