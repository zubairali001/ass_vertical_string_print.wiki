org 100h

.data
str db 'abcd'
size dw 4
initial_pos dw 0
final_pos dw 0

.code 

adjust macro value
    local skip
    local next
        
    cmp value,0
    jg skip
    add value,4000
    jmp next
    
    skip:
    
    cmp ax,4000
    jl next
    sub ax,4000
    
    next:
        
    endm
;------------------------


;---------------------------------------
main proc
    
    mov ax,0xb800
    mov es,ax
    
    mov si,(13-1)*160 + (80-1)*2
    
    mov cx,size
    xor bx,bx
    mov ah,0x07
    
    l1:
    mov al,[str+bx] 
    mov es:si,ax
    add si,160
    inc bx
    loop l1
    
    mov final_pos,si
    sub si,160
    mov initial_pos,si
    
    
    l2:
    call shift
    jmp l2
    
    
    ret
main endp
;---------------------

shift proc
    
    mov ax,initial_pos
    add ax,160
    mov final_pos,ax
    
    cmp final_pos,4000
    JL skip1
    
    sub final_pos,4000
    
    skip1:
    
    mov si,initial_pos
    mov di,final_pos
    mov cx,size
    
    l3:
    adjust si
    adjust di
    
    mov ax,word ptr es:si
    mov es:di,ax
    mov es:si,0x0720
    
    sub si,160
    sub di,160
    
    loop l3
    
    mov ax,final_pos
    
    mov initial_pos,ax
    
    ret
shift endp