//+------------------------------------------------------------------+
//| Simple EMA Scalping Robot                                       |
//| Works best on M1 or M5 timeframe                                |
//+------------------------------------------------------------------+
#property strict

input double LotSize = 0.01;
input int FastEMA = 5;
input int SlowEMA = 20;
input int StopLoss = 200;
input int TakeProfit = 300;
input int Slippage = 3;

int ticket;

int OnInit()
{
   Print("Scalping Robot Started");
   return(INIT_SUCCEEDED);
}

void OnTick()
{
   double fast = iMA(Symbol(),0,FastEMA,0,MODE_EMA,PRICE_CLOSE,0);
   double slow = iMA(Symbol(),0,SlowEMA,0,MODE_EMA,PRICE_CLOSE,0);

   double fastPrev = iMA(Symbol(),0,FastEMA,0,MODE_EMA,PRICE_CLOSE,1);
   double slowPrev = iMA(Symbol(),0,SlowEMA,0,MODE_EMA,PRICE_CLOSE,1);

   if(OrdersTotal()==0)
   {

      if(fastPrev < slowPrev && fast > slow)
      {
         ticket = OrderSend(Symbol(),
                            OP_BUY,
                            LotSize,
                            Ask,
                            Slippage,
                            Ask-StopLoss*Point,
                            Ask+TakeProfit*Point,
                            "Scalp Buy",
                            0,
                            0,
                            clrBlue);
      }

      if(fastPrev > slowPrev && fast < slow)
      {
         ticket = OrderSend(Symbol(),
                            OP_SELL,
                            LotSize,
                            Bid,
                            Slippage,
                            Bid+StopLoss*Point,
                            Bid-TakeProfit*Point,
                            "Scalp Sell",
                            0,
                            0,
                            clrRed);
      }

   }
}
