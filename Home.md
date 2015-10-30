Welcome to the test wiki!

---------------

import java.io.*;
import java.util.*;

public class Solution {
    
    public static void main(String args[] ) throws Exception {
        /* Enter your code here. Read input from STDIN. Print output to STDOUT */
        Scanner s=new Scanner(System.in);
        int t=s.nextInt();
        s.nextLine();
        Stack<Integer> stk=new Stack<Integer>();  //empty
        for(int i=0;i<t;i++){
            String s1=s.nextLine();
            String[] s2=s1.split(" ");
            int k=s2.length;
            if(k==1){
                //pop
                stkpop(stk);
            }
            else if(k==2){
                //push
                int p=Integer.parseInt(s2[k-1]);
                pushstk(stk,p);
                
            }else if(k==3){
                //inc
                int x=Integer.parseInt(s2[k-2]);
                int d=Integer.parseInt(s2[k-1]);
                incstk(stk,x,d);
            }
            
        }
    }
    private static void stkpop(Stack<Integer>  stk){
        if(stk.empty()){
            System.out.println("EMPTY");
        }
        else{
            stk.pop();
            if(stk.empty()){
                System.out.println("EMPTY");
            }else
                System.out.println(stk.peek()); 
        }
        
    }
    private static void pushstk(Stack<Integer>  stk,int p){
        stk.push(p);
        System.out.println(stk.peek());
        
    }
    private static void incstk(Stack<Integer>  stk,int x,int d){
       Stack<Integer>  st2=new Stack<Integer>();
        
        int k=-1;
        for(Integer i:stk){
            k++;
            if(k<x){
                
               // st2.push(i+d);
                stk.set(k,i+d);
            }
            else{
                //st2.push(i);
                stk.set(k,i);
            }
            
        }
        //stk.clear();
        //stk=st2;
        System.out.println(stk.peek());        
    }
}


------------------------------
