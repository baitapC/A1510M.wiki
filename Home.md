int U(int a,int b)
{
int n;
if (a%b==0) return b;
else U(b,a%b);
}
void UCLN(int a,int b)
{
    int n;
    printf("nhap a :  ");scanf("%d",&a);
    printf("nhap b  "); scanf("%d",&b);
    n=U(a,b);
    printf("UCLN la : %d",n);
}


