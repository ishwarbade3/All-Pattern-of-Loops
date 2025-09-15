#include <iostream>
using namespace std;


// ******** Rectrangular Character Pattern *******
// int main (){
//     int n ;
//     cout << "Enter the value of  n : ";
//     cin>>n;
//     for (int  i = 1; i <=n; i++){
//         char ch ='A';
//         for (int j = 1; j <= n; j++) {
//             cout<<ch;
//             ch = ch+1;
//         }
//         cout<<endl;
//     }
// }
  //Output
// ABCDE
// ABCDE
// ABCDE
// ABCDE
// ABCDE

  //*****  Rectrangular Numeric pattern ******
// int main (){
//     int n ;
//     cout << "Enter the value of  n : ";
//     cin>>n;
//     for (int  i = 1; i <=n; i++){
//         for (int j = 1; j <= n; j++) {
//             cout<<i;
//         }
//         cout<<endl;
//     }
// }
  // Output
// 11111
// 22222
// 33333
// 44444
// 55555

  //*****  Rectrangular Numeric pattern ******
// int main (){
//     int n ;
//     cout << "Enter the value of  n : ";
//     cin>>n;
//     for (int  i = 1; i <=n; i++){
//         for (int j = 1; j <= n; j++) {
//             cout<<j;
//         }
//         cout<<endl;
//     }
// }
  //Output
// 12345
// 12345
// 12345
// 12345
// 12345

 //*****  Rectrangular Numeric pattern ******
// int main (){
//     int n ;
//     cout << "Enter the value of  n : ";
//     cin>>n;
//     int num = 1;
//     for (int  i = 1; i <=n; i++){
//         for (int j = 1; j <= n; j++) {
//             cout<<num;
//             num++;
//         }
//         cout<<endl;
//     }
// }
  // Output
// 123
// 456
// 789

 //*****  Rectrangular Character pattern ******
// int main (){
//     int n ;
//     cout << "Enter the value of  n : ";
//     cin>>n;
//     char ch = 'A';
//     for (int  i = 1; i <=n; i++){
//         for (int j = 1; j <= n; j++) {
//             cout<<ch;
//             ch++;
//         }
//         cout<<endl;
//     }
// }
// Output
// ABCDE
// FGHIJ
// KLMNO
// PQRST
// UVWXY

  // ******Left-Aligned Half Pyramid ****** 
// int main (){
//     int n ;
//     cout << "Enter the value of  n : ";
//     cin>>n;

//     for (int  i = 1; i <=n; i++){
//         for (int j = 1; j <= i; j++) {
//             cout<<"*";
//         }
//         cout<<endl;
//     }
// }  
// Output 
// *
// **
// ***
// ****
// *****
 
  // *******Right-Aligned Half Pyramid *******
// int main (){
//     int n ;
//     cout << "Enter the value of  n : ";
//     cin>>n;
//     for (int  i = 1; i <=n; i++){
//         for (int j = 1; j <= n-i; j++) {
//             cout<<" ";
//         }
//         for (int j = 1; j <= i; j++){
//           cout<<"*";
//         }
//         cout<<endl;
//     }
// }
  // Output 
//     *
//    **
//   ***
//  ****
// *****

// ****** Floyd’s Triangle Pattern ******
// int main (){
//     int n ;
//     cout << "Enter the value of  n : ";
//     cin>>n;
//     for (int  i = 1; i <=n; i++){
//         for (int j = 1; j <= i; j++) {
//             cout<<i;
//         }
//         cout<<endl;
//     }
// } 
// Output  
// 1
// 22
// 333
// 4444
// 55555 

  // *******Floyd’s Triangle Pattern *****
// int main (){
//     int n ;
//     cout << "Enter the value of  n : ";
//     cin>>n;
//     int num =1;
//     for (int  i = 1; i <=n; i++){
//         for (int j = 1; j <= i; j++) {
//             cout<<num;
//             num++;
//         }
//         cout<<endl;
//     }
// }
 // output
// 1
// 23
// 456
  // ******* Reverse Number Right Triangle ******
// int main (){
//     int n ;
//     cout << "Enter the value of  n : ";
//     cin>>n;
//     for (int  i = 0; i < n; i++){
//         for (int j = i+1; j > 0; j--) {
//             cout<<j;
//         }
//         cout<<endl;
//     }
// }
 // Output
// 1
// 21
// 321
// 4321
// 54321

  // ******* Right-aligned inverted number triangle ******
// int main (){
//     int n ;
//     cout << "Enter the value of  n : ";
//     cin>>n;
//     for (int  i = 0; i <=n; i++){
//         for (int j = 0; j <= i; j++) {
//             cout<<" ";
//         }
//         for (int j = 0; j <n- i; j++) {
//             cout<<i+1;
//         }
//         cout<<endl;
//     }
// }
 // Output
// 1111
//  222
//   33
//    4
  //*******Inverted Number Pyramid Pattern  (Constant Row Value)********
// int main (){
//     int n ;
//     cout << "Enter the value of  n : ";
//     cin>>n;
//     for (int  i = 0; i <=n; i++){
//         for (int j = 0; j <= i; j++) {
//             cout<<" ";
//         }
//         for (int j = 0; j <n- i; j++) {
//             cout<<i+1<<" ";
//         }
//         cout<<endl;
//     }
// }
 // Output
//  1 1 1 1 1
//   2 2 2 2
//    3 3 3
//     4 4
//      5
  // **************  Number Pyramid Pattern ***************
// int main (){
//     int n ;
//     cout << "Enter the value of  n : ";
//     cin>>n;
//     for (int  i = 0; i <=n; i++){
//         for (int j = 0; j < n-i; j++) {
//             cout<<" ";
//         }
//         for (int j = 0; j <i; j++) {
//             cout<<i;
//         }
//         for (int j= 1; j <i; j++) {
//             cout<<i;
//         }
//         cout<<endl;
//     }
// }
// ******  Output Number Pyramid Pattern *********
//     1
//    222
//   33333
//  4444444
// 555555555

  // *************  Number Pyramid Pattern ************
// int main (){
//     int n ;
//     cout << "Enter the value of  n : ";
//     cin>>n;
//     for (int  i = 0; i <=n; i++){
//         for (int j = 0; j < n-i; j++) {
//             cout<<" ";
//         }
//         for (int j = 1; j <=i; j++) {
//             cout<<j;
//         }
//         for (int j=i-1; j>=1; j--) {
//             cout<<j;
//         }
//         cout<<endl;
//     }
// }
  // ******* Output Number Pyramid Pattern ******
//     1
//    121
//   12321
//  1234321
// 123454321

  //************ Alphabet Pyramid Pattern ************
// int main (){
//     int n ;
//     cout << "Enter the value of  n : ";
//     cin>>n;
//     char ch = 'A';
//     for (int  i = 0; i <=n; i++){
//         for (int j = 0; j < n-i; j++) {
//             cout<<" ";
//         }
//         for (int j = 1; j <=i; j++) {
//             cout<<ch;
//             ch++;
//         }
//         for (int j=i-1; j>=1; j--) {
//             cout<<ch;
//             ch++;
//         }
//         cout<<endl;
//     }
// }
//******  Output Alphabet Pyramid Pattern ******
//     A
//    BCD
//   EFGHI
//  JKLMNOP
// QRSTUVWXY

  //**********  Diamond pattern **********
// int main (){
//     int n ;
//     cout << "Enter the value of  n : ";
//     cin>>n;
//     for (int  i = 1; i <=n; i++){
//          for (int j = 1; j <=n- i; j++) {
//             cout<<" ";
//         }
//         for (int j = 1; j<=i; j++){
//             if ( j == 1){
//                 cout<<"*";
//             }
//             else{
//                  cout<<" ";
//             }
//          }
//          for (int j = 2; j<=i; j++){
//             if (j==i) {
//                 cout<<"*";
//             }
//             else{
//                 cout<<" ";
//             }
//          }
//       cout<<endl;
//     }
//     for (int  i = n-1; i > 0; i--){
//          for (int j = 1; j <=n- i; j++) {
//             cout<<" ";
//         }
//         for (int j = 1; j<=i; j++){
//             if ( j == 1){
//                 cout<<"*";
//             }
//             else{
//                  cout<<" ";
//             }
//          }
//          for (int j = 2; j<=i; j++){
//             if (j==i) {
//                 cout<<"*";
//             }
//             else{
//                 cout<<" ";
//             }
//          }
//       cout<<endl;
//     }
// }
   // Output Hollow Diamond
//    *
//   * *
//  *   *
// *     *
//  *   *
//   * *
//    *

  //************  Butterfly Pattern *************
// int main(){
//     int n;
//     cout<<" Enter the Value of n : ";
//     cin>>n;
//     for (int i = 0; i <n; i++) {
//         for (int j = 0; j <i; j++){
//             cout<<"*";
//         }
//         for (int j = 0; j <= 2*(n-i)-1; j++){
//             cout<<" ";
//         }
//         for (int j = 0; j < i; j++){
//             cout<<"*";
//         }
//     cout<<endl;
//     }
//     for (int i = n; i >= 0; i--) {
//         for (int j = 0; j <i; j++){
//             cout<<"*";
//         }
//         for (int j = 0; j <=2*(n-i)-1; j++){
//             cout<<" ";
//         }
//         for (int j = 0; j < i; j++){
//             cout<<"*";
//         }
//     cout<<endl;
//     }
//     return 0;
// }
  // ******* Output Butter fly *****
// *      *
// **    **
// ***  ***
// ********
// ***  ***
// **    **
// *      *

     //************* Hollow Butterfly Pattern ********** 
// int main()
// {
//     int n;
//     cout << " Enter the Value of n : ";
//     cin >> n;
//     for (int i = 1; i <= n; i++)
//     {
//         for (int j = 1; j <= i; j++)
//         {
//             if (j == 1 || j == i)
//             {
//                 cout << "*";
//             }
//             else
//             {
//                 cout << " ";
//             }
//         }
//         for (int j = 1; j <= 2 * (n - i); j++)
//         {
//             cout << " ";
//         }
//         for (int j = 1; j <= i; j++)
//         {
//             if (j == 1 || j == i)
//             {
//                 cout << "*";
//             }
//             else
//             {
//                 cout << " ";
//             }
//         }
//         cout << endl;
//     }
//     for (int i = n; i > 0; i--)
//     {
//         for (int j = 1; j <= i; j++)
//         {
//             if (j == 1 || j == i)
//             {
//                 cout << "*";
//             }
//             else
//             {
//                 cout << " ";
//             }
//         }
//         for (int j = 1; j <= 2 * (n - i); j++)
//         {
//             cout << " ";
//         }
//         for (int j = 1; j <= i; j++)
//         {
//             if (j == 1 || j == i)
//             {
//                 cout << "*";
//             }
//             else
//             {
//                 cout << " ";
//             }
//         }
//         cout << endl;
//     }
// }
    // Output of Hollow Butter fly   
// *      *
// **    **
// * *  * *
// *  **  *
// *  **  *
// * *  * *
// **    **
// *      *
