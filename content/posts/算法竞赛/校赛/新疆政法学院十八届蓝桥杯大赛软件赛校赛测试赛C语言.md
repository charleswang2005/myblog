---
draft: false
series: 未分类
date: 2026-12-08T00:25:42+08:00
lastmod: 2026-12-08T00:54:29+08:00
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
