## 1. 为什么使用sequence     
sequence主要作用是便于产生测试所用的transaction。在验证过程中直接在driver中产生transaction是不合理的，原因包括：
1. driver的作用是用来将transaction转换为激励信号的，如果将产生transaction的功能放置于driver中，会使driver的功能过于耦合，引发不必要的问题。
2. 如果在某次测试中在driver中直接产生transaction，在另一次测试中产生其他的transaction时就要修改driver的代码，不便于代码重用。     

因此目前大家在搭建验证平台的时候，会习惯在sequence中产生transaction，并将sequence挂载在sequencer中，并将driver和sequencer连接，完成激励的产生。    
## 2. 启动sequence  
sequence的启动有两种方式：直接启动，default sequence启动。
1. 直接启动
```system verilog  
my_sequence my_seq;
my_seq = my_sequence::type_id::create("my_seq");
my_seq.start(sequencer);
```
2. default sequence   
```system verilog  
class case0_sequence extends uvm_sequence #(my_transaction);
   my_transaction m_trans;

   function  new(string name= "case0_sequence");
      super.new(name);
   endfunction 
   
   virtual task pre_body();
      `uvm_info("sequence0", "pre_body is called!!!", UVM_LOW)
   endtask
   
   virtual task post_body();
      `uvm_info("sequence0", "post_body is called!!!", UVM_LOW)
   endtask
   
   virtual task body();
      if(starting_phase != null) 
         starting_phase.raise_objection(this);
      #100;
      `uvm_info("sequence0", "body is called!!!", UVM_LOW)
      if(starting_phase != null) 
         starting_phase.drop_objection(this);
   endtask

   `uvm_object_utils(case0_sequence)
endclass

class my_case0 extends base_test;

   function new(string name = "my_case0", uvm_component parent = null);
      super.new(name,parent);
   endfunction 
   extern virtual function void build_phase(uvm_phase phase); 
   `uvm_component_utils(my_case0)
endclass


function void my_case0::build_phase(uvm_phase phase);
   case0_sequence cseq;
   super.build_phase(phase);

   cseq = new("cseq");
   uvm_config_db#(uvm_sequence_base)::set(this, 
                                           "env.i_agt.sqr.main_phase", 
                                           "default_sequence", 
                                           cseq);
endfunction

class my_case1 extends base_test;
  
   function new(string name = "my_case1", uvm_component parent = null);
      super.new(name,parent);
   endfunction 
   
   extern virtual function void build_phase(uvm_phase phase); 
   `uvm_component_utils(my_case1)
endclass

function void my_case1::build_phase(uvm_phase phase);
   super.build_phase(phase);

   uvm_config_db#(uvm_object_wrapper)::set(this, 
                                           "env.i_agt.sqr.main_phase", 
                                           "default_sequence", 
                                           case0_sequence::type_id::get());
endfunction

```

## 3 sequence的仲裁       
### 3.1 在sequencer上启动多个sequence   
允许在同一个sequencer上同时启动多个sequence，如下：
```system verilog  
task my_case0::main_phase(uvm_phase phase);
   sequence0 seq0;
   sequence1 seq1;

   seq0 = new("seq0");
   seq0.starting_phase = phase;
   seq1 = new("seq1");
   seq1.starting_phase = phase;
   env.i_agt.sqr.set_arbitration(SEQ_ARB_STRICT_FIFO);
   fork
      seq0.start(env.i_agt.sqr);
      seq1.start(env.i_agt.sqr);
   join
endtask
```
那么两个sequence之间的顺序该如何调度呢，这就和sequence的优先级以及当前平台的仲裁模式有关了。  
1. sequence的优先级   
每个sequence在做uvm_do时都有一个优先级参数，优先级参数要求大于等于-1，数值越大优先级越高，默认情况下优先级参数为-1。
sequence的优先级可以自己更改。使用uvm_do_pri()或者uvm_do_pri_with()   
```system verilog  
`uvm_do_pri(transaction, priority)
`uvm_do_pri_with(transaction, priority,constraint)
```
### 3.2 多个sequence的仲裁模式     
|仲裁模式|描述|
|--|--|  
|    SEQ_ARB_FIFO    |     默认情况下sequencer的仲裁算法，它会严格遵循先入先出的顺序， 而不会考虑优先级       |    
|SEQ_ARB_WEIGHTED|加权的仲裁   |
|SEQ_ARB_RANDOM|完全随机选择   |
|SEQ_ARB_STRICT_FIFO|严格按照优先级的,当有多个同一优先级的sequence时， 按照先入先出的顺序选择  |
|SEQ_ARB_STRICT_RANDOM|是严格按照优先级的， 当有多个同一优先级的sequence时， 随机从最高优先级中选择  |
|SEQ_ARB_USER|用户可以自定义一种新的仲裁算法   |  

### 3.3 通过lock使sequence独占sequencer     
每个sequencer可能挂载多个sequence，那么如果我们想让一个sequence临时独占这个sequencer就可以使用lock方法。
```system verilog  
class sequence1 extends uvm_sequence #(my_transaction);
   my_transaction m_trans;

   function  new(string name= "sequence1");
      super.new(name);
   endfunction 
   
   virtual task body();
      if(starting_phase != null) 
         starting_phase.raise_objection(this);
      repeat (3) begin
         `uvm_do_with(m_trans, {m_trans.pload.size < 500;})
         `uvm_info("sequence1", "send one transaction", UVM_MEDIUM)
      end
      lock();
      `uvm_info("sequence1", "locked the sequencer ", UVM_MEDIUM)
      repeat (4) begin
         `uvm_do_with(m_trans, {m_trans.pload.size < 500;})
         `uvm_info("sequence1", "send one transaction", UVM_MEDIUM)
      end
      `uvm_info("sequence1", "unlocked the sequencer ", UVM_MEDIUM)
      unlock();
      repeat (3) begin
         `uvm_do_with(m_trans, {m_trans.pload.size < 500;})
         `uvm_info("sequence1", "send one transaction", UVM_MEDIUM)
      end
      #100;
      if(starting_phase != null) 
         starting_phase.drop_objection(this);
   endtask

   `uvm_object_utils(sequence1)
endclass
```
在lock和unlock之间的transaction是不接受仲裁的，这些transaction可以独占sequencer，当unlock之后在继续接受仲裁。  

## 4 在sequence访问sequencer的成员     
### 4.1  m_sequencer   
sequence有一个成员m_sequencer，代表该sequence所被挂载的sequencer的指针。但是我们不能直接通过m_sequencer访问sequencer的成员，因为m_sequencer的类型是uvm_sequencer_base（uvm_sequencer派生于此）。因此在使用时需要提前通过cast进行类型转换。
```system verilog  
virtual task body();
	my_sequencer x_sequencer;
…
	$cast(x_sequencer, m_sequencer);
	repeat (10) begin
		`uvm_do_with(m_trans, {m_trans.dmac == x_sequencer.dmac;
		m_trans.smac == x_sequencer.smac;})
	end
…
endtask
```

### 4.2 p_sequencer
通过m_sequencer访问要进行类型转换实在是过于麻烦，我们可以直接使用p_sequencer进行sequence的挂载sequencer的访问。
要使用p_sequencer之前，需要在sequence内声明p_sequencer的类型，声明类型使用内建方法uvm_declare_p_sequencer(SEQUENCER)。
```system verilog  
class case0_sequence extends uvm_sequence #(my_transaction);
my_transaction m_trans;
	`uvm_object_utils(case0_sequence)
	`uvm_declare_p_sequencer(my_sequencer)
…
endclass

class case0_sequence extends uvm_sequence #(my_transaction);
…
	virtual task body();
…
		repeat (10) begin
			`uvm_do_with(m_trans, {m_trans.dmac == p_sequencer.dmac;
			m_trans.smac == p_sequencer.smac;})
		end
…
	endtask
endclass
```

