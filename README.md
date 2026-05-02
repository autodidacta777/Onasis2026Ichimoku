//+------------------------------------------------------------------+
//| Onasis Ichimoku EA — Backtesting Ready                           |
//+------------------------------------------------------------------+
#property copyright "Onasis"
#property version   "1.00"
#property strict

// ===== INPUTS =====
input int Tenkan       = 9;
input int Kijun        = 26;
input int Senkou       = 52;

input double Lots        = 0.01;
input int    StopLoss    = 300;
input int    TakeProfit  = 600;
input int    Slippage    = 3;
input int    Magic       = 123456;
input int    MaxReentries = 3;

// ===== TRAILING =====
input int TrailStartPips    = 80;
input int TrailDistancePips = 40;

// ===== ESTADO =====
int  trend      = 0;
bool tenkanUsed = false;
int  reentries  = 0;

//+------------------------------------------------------------------+
// Pip normalizado
//+------------------------------------------------------------------+
double Pip()
{
   if(Digits == 3 || Digits == 5) return Point * 10;
   return Point;
}

//+------------------------------------------------------------------+
// Nueva barra
//+------------------------------------------------------------------+
bool NuevaVela()
{
   static datetime ultimaVela = 0;
   if(Time[0] != ultimaVela)
   {
      ultimaVela = Time[0];
      return true;
   }
   return false;
}

//+------------------------------------------------------------------+
// Hay órdenes de este EA
//+------------------------------------------------------------------+
bool HayOrdenes()
{
   for(int i = 0; i < OrdersTotal(); i++)
      if(OrderSelect(i, SELECT_BY_POS, MODE_TRADES))
         if(OrderSymbol() == Symbol() && OrderMagicNumber() == Magic)
            return true;
   return false;
}

int ContarOrdenes()
{
   int cnt = 0;
   for(int i = 0; i < OrdersTotal(); i++)
      if(OrderSelect(i, SELECT_BY_POS, MODE_TRADES))
         if(OrderSymbol() == Symbol() && OrderMagicNumber() == Magic)
            cnt++;
   return cnt;
}

//+------------------------------------------------------------------+
// Trailing Stop
//+------------------------------------------------------------------+
void TrailingStop()
{
   double pip = Pip();

   for(int i = 0; i < OrdersTotal(); i++)
   {
      if(!OrderSelect(i, SELECT_BY_POS, MODE_TRADES)) continue;
      if(OrderSymbol()      != Symbol()) continue;
      if(OrderMagicNumber() != Magic)    continue;

      if(OrderType() == OP_BUY)
      {
         double profitPips = (Bid - OrderOpenPrice()) / pip;
         if(profitPips >= TrailStartPips)
         {
            double newSL = Bid - TrailDistancePips * pip;
            if(newSL > OrderStopLoss())
               OrderModify(OrderTicket(), OrderOpenPrice(),
                           NormalizeDouble(newSL, Digits),
                           OrderTakeProfit(), 0, clrGreen);
         }
      }

      if(OrderType() == OP_SELL)
      {
         double profitPips = (OrderOpenPrice() - Ask) / pip;
         if(profitPips >= TrailStartPips)
         {
            double newSL = Ask + TrailDistancePips * pip;
            if(OrderStopLoss() == 0 || newSL < OrderStopLoss())
               OrderModify(OrderTicket(), OrderOpenPrice(),
                           NormalizeDouble(newSL, Digits),
                           OrderTakeProfit(), 0, clrRed);
         }
      }
   }
}

//+------------------------------------------------------------------+
// OnInit
//+------------------------------------------------------------------+
int OnInit()
{
   Print("Onasis Ichimoku EA iniciado. Magic=", Magic);
   return INIT_SUCCEEDED;
}

//+------------------------------------------------------------------+
// OnDeinit
//+------------------------------------------------------------------+
void OnDeinit(const int reason)
{
   Comment("");
}

//+------------------------------------------------------------------+
// OnTick
//+------------------------------------------------------------------+
void OnTick()
{
   double pip = Pip();

   // Trailing en cada tick
   TrailingStop();

   // Lógica de entrada solo en nueva vela
   if(!NuevaVela()) return;

   // ===== ICHIMOKU — barra 1 (vela cerrada) =====
   double tenkan_ = iIchimoku(NULL, 0, Tenkan, Kijun, Senkou, MODE_TENKANSEN,   1);
   double kijun_  = iIchimoku(NULL, 0, Tenkan, Kijun, Senkou, MODE_KIJUNSEN,    1);
   double chikou  = iIchimoku(NULL, 0, Tenkan, Kijun, Senkou, MODE_CHIKOUSPAN,  Kijun + 1);
   double precio  = Close[Kijun + 1];
   double spanA   = iIchimoku(NULL, 0, Tenkan, Kijun, Senkou, MODE_SENKOUSPANA, 1);
   double spanB   = iIchimoku(NULL, 0, Tenkan, Kijun, Senkou, MODE_SENKOUSPANB, 1);
   double nubeSup = MathMax(spanA, spanB);
   double nubeInf = MathMin(spanA, spanB);

   // ===== CONFIRMACIONES =====
   bool BullConfirm = tenkan_ > kijun_ && chikou > precio && Close[1] > nubeSup;
   bool BearConfirm = tenkan_ < kijun_ && chikou < precio && Close[1] < nubeInf;

   bool BullTenkan = BullConfirm && Low[1]  <= tenkan_;
   bool BearTenkan = BearConfirm && High[1] >= tenkan_;

   bool BullKijun  = BullConfirm && Low[1]  <= kijun_;
   bool BearKijun  = BearConfirm && High[1] >= kijun_;

   // ===== RESET =====
   if(!BullConfirm && trend ==  1) { trend = 0; tenkanUsed = false; reentries = 0; }
   if(!BearConfirm && trend == -1) { trend = 0; tenkanUsed = false; reentries = 0; }

   // ===== ENTRADA TENKAN =====
   if(!HayOrdenes())
   {
      if(BullTenkan && !tenkanUsed)
      {
         double sl = NormalizeDouble(Bid - StopLoss   * pip, Digits);
         double tp = NormalizeDouble(Bid + TakeProfit * pip, Digits);
         int ticket = OrderSend(Symbol(), OP_BUY, Lots, Ask, Slippage,
                                sl, tp, "Bull Tenkan", Magic, 0, clrLime);
         if(ticket > 0) { trend = 1; tenkanUsed = true; }
         else Print("Error BUY Tenkan: ", GetLastError());
      }

      if(BearTenkan && !tenkanUsed)
      {
         double sl = NormalizeDouble(Ask + StopLoss   * pip, Digits);
         double tp = NormalizeDouble(Ask - TakeProfit * pip, Digits);
         int ticket = OrderSend(Symbol(), OP_SELL, Lots, Bid, Slippage,
                                sl, tp, "Bear Tenkan", Magic, 0, clrRed);
         if(ticket > 0) { trend = -1; tenkanUsed = true; }
         else Print("Error SELL Tenkan: ", GetLastError());
      }
   }

   // ===== REENTRADAS KIJUN =====
   if(reentries < MaxReentries && !HayOrdenes())
   {
      if(BullKijun && trend == 1)
      {
         double sl = NormalizeDouble(Bid - StopLoss   * pip, Digits);
         double tp = NormalizeDouble(Bid + TakeProfit * pip, Digits);
         int ticket = OrderSend(Symbol(), OP_BUY, Lots, Ask, Slippage,
                                sl, tp, "Bull Kijun", Magic, 0, clrGreen);
         if(ticket > 0) reentries++;
         else Print("Error BUY Kijun: ", GetLastError());
      }

      if(BearKijun && trend == -1)
      {
         double sl = NormalizeDouble(Ask + StopLoss   * pip, Digits);
         double tp = NormalizeDouble(Ask - TakeProfit * pip, Digits);
         int ticket = OrderSend(Symbol(), OP_SELL, Lots, Bid, Slippage,
                                sl, tp, "Bear Kijun", Magic, 0, clrRed);
         if(ticket > 0) reentries++;
         else Print("Error SELL Kijun: ", GetLastError());
      }
   }

   // ===== PANEL EN COMENTARIO (compatible con backtesting) =====
   string info = "";
   info += "=== ONASIS ICHIMOKU EA ===\n";
   info += "Trend : " + (trend == 1 ? "BULL" : trend == -1 ? "BEAR" : "---") + "\n";
   info += "BullConfirm : " + (BullConfirm ? "SI" : "NO") + "\n";
   info += "BearConfirm : " + (BearConfirm ? "SI" : "NO") + "\n";
   info += "BullTenkan  : " + (BullTenkan  ? "SI" : "NO") + "\n";
   info += "BearTenkan  : " + (BearTenkan  ? "SI" : "NO") + "\n";
   info += "BullKijun   : " + (BullKijun   ? "SI" : "NO") + "\n";
   info += "BearKijun   : " + (BearKijun   ? "SI" : "NO") + "\n";
   info += "Reentradas  : " + string(reentries) + "/" + string(MaxReentries) + "\n";
   info += "Ordenes act : " + string(ContarOrdenes()) + "\n";
   info += "Magic       : " + string(Magic) + "\n";
   Comment(info);
}
