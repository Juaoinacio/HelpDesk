# Documento de Design - Sistema de Helpdesk

## Visão Geral

O sistema de helpdesk será desenvolvido como uma aplicação web full-stack usando Node.js/Express no backend com Socket.IO para comunicação em tempo real, React no frontend, e PostgreSQL como banco de dados principal. A arquitetura seguirá o padrão MVC com separação clara de responsabilidades.

## Arquitetura

### Stack Tecnológica
- **Backend**: NestJS + TypeScript
- **Tempo Real**: Socket.IO integrado com NestJS WebSockets
- **Banco de Dados**: PostgreSQL com Prisma ORM
- **Autenticação**: JWT + Passport.js + bcrypt
- **Validação**: class-validator + class-transformer
- **Frontend**: React + TypeScript + Tailwind CSS
- **Cache**: Redis para sessões e cache de dados
- **Upload de Arquivos**: Multer integrado + AWS S3 ou storage local
- **Documentação**: Swagger/OpenAPI automático

### Arquitetura de Alto Nível
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   NestJS API    │    │   Database      │
│   (React)       │◄──►│   (Modular)     │◄──►│   (PostgreSQL)  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │              ┌─────────────────┐              │
         └──────────────►│ WebSocket       │              │
                         │ Gateway         │              │
                         └─────────────────┘              │
                                  │                       │
                         ┌─────────────────┐              │
                         │   Redis Cache   │◄─────────────┘
                         └─────────────────┘
```

### Estrutura de Módulos NestJS
```
src/
├── app.module.ts
├── auth/
│   ├── auth.module.ts
│   ├── auth.controller.ts
│   ├── auth.service.ts
│   ├── guards/
│   └── strategies/
├── users/
│   ├── users.module.ts
│   ├── users.controller.ts
│   ├── users.service.ts
│   └── dto/
├── tickets/
│   ├── tickets.module.ts
│   ├── tickets.controller.ts
│   ├── tickets.service.ts
│   └── dto/
├── comments/
├── groups/
├── notifications/
├── reports/
├── websockets/
├── database/
└── common/
    ├── decorators/
    ├── filters/
    ├── guards/
    ├── interceptors/
    └── pipes/
```

## Componentes e Interfaces

### 1. Modelos de Dados (Models)

#### User
```typescript
interface User {
  id: string;
  email: string;
  name: string;
  password: string; // hash
  role: UserRole;
  groupId?: string;
  isActive: boolean;
  createdAt: Date;
  updatedAt: Date;
}

enum UserRole {
  EMPLOYEE = 'employee',
  TECHNICIAN = 'technician',
  MANAGER = 'manager',
  ADMIN = 'admin'
}
```

#### Group
```typescript
interface Group {
  id: string;
  name: string;
  description: string;
  permissions: string[];
  specialization?: TicketCategory;
  createdAt: Date;
  updatedAt: Date;
}
```

#### Ticket
```typescript
interface Ticket {
  id: string;
  number: string; // auto-generated unique
  title: string;
  description: string;
  category: TicketCategory;
  priority: TicketPriority;
  status: TicketStatus;
  requesterId: string;
  assignedToId?: string;
  groupId?: string;
  resolution?: string;
  // SLA fields
  firstResponseDeadline: Date;
  resolutionDeadline: Date;
  firstResponseAt?: Date;
  slaBreached: boolean;
  // Timestamps
  createdAt: Date;
  updatedAt: Date;
  resolvedAt?: Date;
  closedAt?: Date;
}

interface SLAConfig {
  priority: TicketPriority;
  firstResponseHours: number;
  resolutionHours: number;
}

// Configuração padrão de SLA
const DEFAULT_SLA: Record<TicketPriority, SLAConfig> = {
  [TicketPriority.CRITICAL]: { priority: TicketPriority.CRITICAL, firstResponseHours: 1, resolutionHours: 4 },
  [TicketPriority.HIGH]: { priority: TicketPriority.HIGH, firstResponseHours: 2, resolutionHours: 8 },
  [TicketPriority.MEDIUM]: { priority: TicketPriority.MEDIUM, firstResponseHours: 4, resolutionHours: 24 },
  [TicketPriority.LOW]: { priority: TicketPriority.LOW, firstResponseHours: 8, resolutionHours: 72 }
};
```

enum TicketCategory {
  HARDWARE = 'hardware',
  SOFTWARE = 'software',
  NETWORK = 'network',
  ACCESS = 'access',
  OTHER = 'other'
}

enum TicketPriority {
  LOW = 'low',
  MEDIUM = 'medium',
  HIGH = 'high',
  CRITICAL = 'critical'
}

enum TicketStatus {
  OPEN = 'open',
  IN_PROGRESS = 'in_progress',
  RESOLVED = 'resolved',
  CLOSED = 'closed',
  CANCELLED = 'cancelled'
}
```

#### Comment
```typescript
interface Comment {
  id: string;
  ticketId: string;
  authorId: string;
  content: string;
  attachments?: string[];
  isInternal: boolean; // comentários internos só para técnicos
  createdAt: Date;
  updatedAt: Date;
}
```

#### Notification
```typescript
interface Notification {
  id: string;
  userId: string;
  ticketId: string;
  type: NotificationType;
  message: string;
  isRead: boolean;
  createdAt: Date;
}

enum NotificationType {
  TICKET_CREATED = 'ticket_created',
  TICKET_ASSIGNED = 'ticket_assigned',
  TICKET_UPDATED = 'ticket_updated',
  TICKET_RESOLVED = 'ticket_resolved',
  COMMENT_ADDED = 'comment_added'
}
```

### 2. Controladores (Controllers) - NestJS

#### AuthController
```typescript
@Controller('auth')
export class AuthController {
  @Post('login')
  @ApiOperation({ summary: 'Autenticação de usuário' })
  async login(@Body() loginDto: LoginDto): Promise<AuthResponse>

  @Post('logout')
  @UseGuards(JwtAuthGuard)
  async logout(@Req() req): Promise<void>

  @Get('me')
  @UseGuards(JwtAuthGuard)
  @ApiOperation({ summary: 'Dados do usuário logado' })
  async getProfile(@Req() req): Promise<UserResponse>

  @Post('refresh')
  @ApiOperation({ summary: 'Renovar token JWT' })
  async refresh(@Body() refreshDto: RefreshTokenDto): Promise<AuthResponse>
}
```

#### TicketController
```typescript
@Controller('tickets')
@UseGuards(JwtAuthGuard)
@ApiTags('tickets')
export class TicketController {
  @Get()
  @ApiOperation({ summary: 'Listar chamados com filtros' })
  async findAll(@Query() query: TicketQueryDto): Promise<PaginatedResponse<Ticket>>

  @Post()
  @ApiOperation({ summary: 'Criar novo chamado' })
  async create(@Body() createTicketDto: CreateTicketDto, @Req() req): Promise<Ticket>

  @Get(':id')
  @ApiOperation({ summary: 'Detalhes de um chamado' })
  async findOne(@Param('id') id: string): Promise<Ticket>

  @Put(':id')
  @UseGuards(RolesGuard)
  @Roles(UserRole.TECHNICIAN, UserRole.MANAGER, UserRole.ADMIN)
  async update(@Param('id') id: string, @Body() updateTicketDto: UpdateTicketDto): Promise<Ticket>

  @Put(':id/assign')
  @UseGuards(RolesGuard)
  @Roles(UserRole.MANAGER, UserRole.ADMIN)
  async assign(@Param('id') id: string, @Body() assignDto: AssignTicketDto): Promise<Ticket>

  @Put(':id/resolve')
  @UseGuards(RolesGuard)
  @Roles(UserRole.TECHNICIAN, UserRole.MANAGER, UserRole.ADMIN)
  async resolve(@Param('id') id: string, @Body() resolveDto: ResolveTicketDto): Promise<Ticket>

  @Put(':id/close')
  async close(@Param('id') id: string, @Req() req): Promise<Ticket>
}
```

#### CommentController
```typescript
@Controller('tickets/:ticketId/comments')
@UseGuards(JwtAuthGuard)
export class CommentController {
  @Get()
  async findAll(@Param('ticketId') ticketId: string): Promise<Comment[]>

  @Post()
  async create(@Param('ticketId') ticketId: string, @Body() createCommentDto: CreateCommentDto, @Req() req): Promise<Comment>

  @Put(':id')
  async update(@Param('id') id: string, @Body() updateCommentDto: UpdateCommentDto, @Req() req): Promise<Comment>

  @Delete(':id')
  async remove(@Param('id') id: string, @Req() req): Promise<void>
}
```

#### UserController
```typescript
@Controller('users')
@UseGuards(JwtAuthGuard, RolesGuard)
@ApiTags('users')
export class UserController {
  @Get()
  @Roles(UserRole.ADMIN, UserRole.MANAGER)
  async findAll(@Query() query: UserQueryDto): Promise<PaginatedResponse<User>>

  @Post()
  @Roles(UserRole.ADMIN)
  async create(@Body() createUserDto: CreateUserDto): Promise<User>

  @Put(':id')
  @Roles(UserRole.ADMIN)
  async update(@Param('id') id: string, @Body() updateUserDto: UpdateUserDto): Promise<User>

  @Delete(':id')
  @Roles(UserRole.ADMIN)
  async remove(@Param('id') id: string): Promise<void>
}
```

#### GroupController
```typescript
@Controller('groups')
@UseGuards(JwtAuthGuard, RolesGuard)
@Roles(UserRole.ADMIN)
export class GroupController {
  @Get()
  async findAll(): Promise<Group[]>

  @Post()
  async create(@Body() createGroupDto: CreateGroupDto): Promise<Group>

  @Put(':id')
  async update(@Param('id') id: string, @Body() updateGroupDto: UpdateGroupDto): Promise<Group>

  @Delete(':id')
  async remove(@Param('id') id: string): Promise<void>
}
```

#### ReportController
```typescript
@Controller('reports')
@UseGuards(JwtAuthGuard, RolesGuard)
@Roles(UserRole.MANAGER, UserRole.ADMIN)
export class ReportController {
  @Get('dashboard')
  async getDashboard(@Query() query: DashboardQueryDto): Promise<DashboardData>

  @Get('tickets')
  async getTicketReport(@Query() query: ReportQueryDto): Promise<TicketReport>

  @Get('performance')
  async getPerformanceReport(@Query() query: PerformanceQueryDto): Promise<PerformanceReport>
}
```

### 3. Serviços (Services) - NestJS

#### TicketService
```typescript
@Injectable()
export class TicketService {
  constructor(
    private prisma: PrismaService,
    private notificationService: NotificationService,
    private websocketGateway: WebsocketGateway
  ) {}

  async create(createTicketDto: CreateTicketDto, requesterId: string): Promise<Ticket>
  async findAll(query: TicketQueryDto, userId: string, userRole: UserRole): Promise<PaginatedResponse<Ticket>>
  async findOne(id: string, userId: string, userRole: UserRole): Promise<Ticket>
  async update(id: string, updateTicketDto: UpdateTicketDto): Promise<Ticket>
  async assign(id: string, assigneeId: string): Promise<Ticket>
  async resolve(id: string, resolution: string): Promise<Ticket>
  async close(id: string): Promise<Ticket>
  private async autoAssign(ticket: Ticket): Promise<string | null>
  private async validateStatusTransition(currentStatus: TicketStatus, newStatus: TicketStatus): Promise<boolean>
}
```

#### NotificationService
```typescript
@Injectable()
export class NotificationService {
  constructor(
    private prisma: PrismaService,
    private websocketGateway: WebsocketGateway,
    private emailService: EmailService
  ) {}

  async createNotification(notification: CreateNotificationDto): Promise<Notification>
  async sendRealTimeNotification(userId: string, notification: Notification): Promise<void>
  async sendEmailNotification(userId: string, notification: Notification): Promise<void>
  async markAsRead(notificationId: string, userId: string): Promise<void>
  async getUserNotifications(userId: string, isRead?: boolean): Promise<Notification[]>
}
```

#### ReportService
```typescript
@Injectable()
export class ReportService {
  constructor(private prisma: PrismaService) {}

  async getDashboardData(query: DashboardQueryDto): Promise<DashboardData>
  async getTicketReport(query: ReportQueryDto): Promise<TicketReport>
  async getPerformanceReport(query: PerformanceQueryDto): Promise<PerformanceReport>
  private async calculateAverageResolutionTime(filters: any): Promise<number>
  private async getTicketsByStatus(filters: any): Promise<StatusCount[]>
  private async getTechnicianPerformance(filters: any): Promise<TechnicianStats[]>
}
```

#### FileService
```typescript
@Injectable()
export class FileService {
  constructor(@Inject('STORAGE_CONFIG') private storageConfig: StorageConfig) {}

  async uploadFile(file: Express.Multer.File, ticketId: string): Promise<string>
  async deleteFile(fileUrl: string): Promise<void>
  async validateFile(file: Express.Multer.File): Promise<boolean>
  private async compressImage(file: Express.Multer.File): Promise<Buffer>
}
```

### 4. Guards, Interceptors e Pipes - NestJS

#### Guards
```typescript
@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {
  canActivate(context: ExecutionContext): boolean | Promise<boolean> | Observable<boolean>
  handleRequest(err: any, user: any, info: any): any
}

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}
  canActivate(context: ExecutionContext): boolean
}

@Injectable()
export class ThrottlerGuard extends ThrottlerGuard {
  protected getTracker(req: Record<string, any>): string
}
```

#### Interceptors
```typescript
@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any>
}

@Injectable()
export class TransformInterceptor<T> implements NestInterceptor<T, Response<T>> {
  intercept(context: ExecutionContext, next: CallHandler): Observable<Response<T>>
}
```

#### Pipes
```typescript
@Injectable()
export class ValidationPipe implements PipeTransform<any> {
  async transform(value: any, { metatype }: ArgumentMetadata): Promise<any>
}

@Injectable()
export class ParseUUIDPipe implements PipeTransform<string, string> {
  transform(value: string, metadata: ArgumentMetadata): string
}
```

#### DTOs (Data Transfer Objects)
```typescript
export class CreateTicketDto {
  @IsString()
  @IsNotEmpty()
  @ApiProperty()
  title: string;

  @IsString()
  @IsNotEmpty()
  @ApiProperty()
  description: string;

  @IsEnum(TicketCategory)
  @ApiProperty({ enum: TicketCategory })
  category: TicketCategory;

  @IsEnum(TicketPriority)
  @ApiProperty({ enum: TicketPriority })
  priority: TicketPriority;
}

export class LoginDto {
  @IsEmail()
  @ApiProperty()
  email: string;

  @IsString()
  @MinLength(6)
  @ApiProperty()
  password: string;
}
```

## Modelos de Dados (Database Schema)

### Relacionamentos
```sql
Users (1) ──── (N) Tickets (requester)
Users (1) ──── (N) Tickets (assigned_to)
Users (1) ──── (N) Comments
Groups (1) ──── (N) Users
Groups (1) ──── (N) Tickets
Tickets (1) ──── (N) Comments
Users (1) ──── (N) Notifications
```

### Índices Importantes
- `tickets(status, priority)` - Para listagens filtradas
- `tickets(requester_id)` - Para chamados do usuário
- `tickets(assigned_to_id)` - Para chamados do técnico
- `comments(ticket_id, created_at)` - Para timeline de comentários
- `notifications(user_id, is_read)` - Para notificações não lidas

## Tratamento de Erros

### Estratégia de Erro
1. **Validação de Entrada**: Erros 400 com detalhes específicos
2. **Autenticação**: Erros 401 para tokens inválidos
3. **Autorização**: Erros 403 para permissões insuficientes
4. **Recursos Não Encontrados**: Erros 404 com mensagens claras
5. **Erros de Servidor**: Erros 500 com logging detalhado

### Logging
- Winston para logging estruturado
- Diferentes níveis: error, warn, info, debug
- Rotação de logs diária
- Logs de auditoria para ações críticas

## Estratégia de Testes

### Testes Unitários
- Jest para testes de serviços e utilitários
- Mocking de dependências externas
- Cobertura mínima de 80%

### Testes de Integração
- Supertest para testes de API
- Banco de dados de teste isolado
- Testes de fluxos completos

### Testes E2E
- Cypress para testes de interface
- Cenários críticos de usuário
- Testes de notificações em tempo real

### Testes de Performance
- Artillery para testes de carga
- Monitoramento de tempo de resposta
- Testes de concorrência para Socket.IO

## Segurança

### Autenticação e Autorização
- JWT com refresh tokens
- Bcrypt para hash de senhas
- Rate limiting por endpoint
- CORS configurado adequadamente

### Validação de Dados
- Sanitização de entrada
- Validação de tipos e formatos
- Prevenção de SQL injection (usando ORM)
- Validação de uploads de arquivo

### Auditoria
- Log de todas as ações críticas
- Rastreamento de mudanças em chamados
- Monitoramento de tentativas de acesso

## Performance e Escalabilidade

### Cache
- Redis para cache de sessões
- Cache de consultas frequentes
- Cache de dados de usuário logado

### Otimizações de Banco
- Índices otimizados para consultas frequentes
- Paginação para listagens grandes
- Queries otimizadas com joins eficientes

### Real-time com WebSocket Gateway
```typescript
@WebSocketGateway({
  cors: { origin: '*' },
  adapter: createAdapter(redisIoAdapter)
})
export class WebsocketGateway implements OnGatewayConnection, OnGatewayDisconnect {
  @WebSocketServer()
  server: Server;

  constructor(private jwtService: JwtService) {}

  async handleConnection(client: Socket): Promise<void>
  async handleDisconnect(client: Socket): Promise<void>

  @SubscribeMessage('join-room')
  async handleJoinRoom(client: Socket, payload: { ticketId: string }): Promise<void>

  @SubscribeMessage('leave-room')
  async handleLeaveRoom(client: Socket, payload: { ticketId: string }): Promise<void>

  async sendNotificationToUser(userId: string, notification: any): Promise<void>
  async sendTicketUpdate(ticketId: string, update: any): Promise<void>
  async sendCommentUpdate(ticketId: string, comment: any): Promise<void>
}
```

- Socket.IO integrado com NestJS WebSockets
- Redis adapter para múltiplas instâncias
- Rooms por usuário e por ticket
- Autenticação JWT para WebSocket connections
- Throttling de eventos em tempo real