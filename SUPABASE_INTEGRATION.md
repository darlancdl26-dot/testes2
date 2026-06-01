# Integração com Supabase - Exemplos de Código

Este documento mostra como integrar dados reais do Supabase no lugar dos dados mockados.

## 📋 Índice

1. [Configuração Inicial](#configuração-inicial)
2. [Buscar Veículos](#buscar-veículos)
3. [Filtrar Veículos](#filtrar-veículos)
4. [Buscar Concessionárias](#buscar-concessionárias)
5. [Buscar Peças](#buscar-peças)
6. [Criar Pedido](#criar-pedido)
7. [Upload de Imagens](#upload-de-imagens)
8. [Realtime](#realtime)

---

## Configuração Inicial

O cliente Supabase já está configurado em `src/lib/supabase.ts`:

```typescript
import { createClient } from '@supabase/supabase-js';

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL;
const supabaseAnonKey = import.meta.env.VITE_SUPABASE_ANON_KEY;

export const supabase = createClient(supabaseUrl, supabaseAnonKey);
```

---

## Buscar Veículos

### Exemplo: Página Home

Substitua os dados mockados em `src/pages/Home.tsx`:

```typescript
import { useEffect, useState } from 'react';
import { supabase } from '../lib/supabase';
import { Vehicle } from '../types';

const Home: React.FC = () => {
  const [vehicles, setVehicles] = useState<Vehicle[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetchVehicles();
  }, []);

  const fetchVehicles = async () => {
    try {
      setLoading(true);
      
      const { data, error } = await supabase
        .from('vehicles')
        .select(`
          *,
          dealerships (
            id,
            name,
            latitude,
            longitude
          )
        `)
        .eq('status', 'available')
        .order('created_at', { ascending: false })
        .limit(8);

      if (error) throw error;

      // Transformar dados para o formato esperado
      const transformedVehicles: Vehicle[] = data.map((v: any) => ({
        id: v.id,
        type: v.type,
        brand: v.brand,
        model: v.model,
        year: v.year,
        price: v.price,
        image_url: v.image_url,
        description: v.description,
        specifications: v.specifications,
        dealership_id: v.dealership_id,
        dealership_name: v.dealerships?.name || 'N/A',
        dealership_distance: calculateDistance(
          userLocation, 
          v.dealerships?.latitude, 
          v.dealerships?.longitude
        ),
        created_at: v.created_at,
      }));

      setVehicles(transformedVehicles);
    } catch (error) {
      console.error('Erro ao buscar veículos:', error);
      toast.error('Erro ao carregar veículos');
    } finally {
      setLoading(false);
    }
  };

  // ... resto do componente
};

// Função auxiliar para calcular distância
function calculateDistance(
  lat1: number,
  lon1: number,
  lat2: number,
  lon2: number
): number {
  const R = 6371; // Raio da Terra em km
  const dLat = (lat2 - lat1) * Math.PI / 180;
  const dLon = (lon2 - lon1) * Math.PI / 180;
  const a =
    Math.sin(dLat / 2) * Math.sin(dLat / 2) +
    Math.cos(lat1 * Math.PI / 180) * Math.cos(lat2 * Math.PI / 180) *
    Math.sin(dLon / 2) * Math.sin(dLon / 2);
  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
  return Math.round(R * c * 10) / 10;
}
```

---

## Filtrar Veículos

### Exemplo: Página Automóveis com Filtros

```typescript
const Automobiles: React.FC = () => {
  const [vehicles, setVehicles] = useState<Vehicle[]>([]);
  const [searchTerm, setSearchTerm] = useState('');
  const [filters, setFilters] = useState({
    brand: '',
    yearMin: 2020,
    yearMax: 2024,
    priceMin: 0,
    priceMax: 500000,
  });

  const fetchVehicles = async () => {
    let query = supabase
      .from('vehicles')
      .select(`
        *,
        dealerships (
          id,
          name,
          latitude,
          longitude
        )
      `)
      .eq('type', 'car')
      .eq('status', 'available');

    // Filtro de busca
    if (searchTerm) {
      query = query.or(`brand.ilike.%${searchTerm}%,model.ilike.%${searchTerm}%`);
    }

    // Filtros de marca
    if (filters.brand) {
      query = query.eq('brand', filters.brand);
    }

    // Filtros de ano
    query = query
      .gte('year', filters.yearMin)
      .lte('year', filters.yearMax);

    // Filtros de preço
    query = query
      .gte('price', filters.priceMin)
      .lte('price', filters.priceMax);

    const { data, error } = await query.order('created_at', { ascending: false });

    if (error) {
      console.error(error);
      toast.error('Erro ao buscar veículos');
      return;
    }

    setVehicles(transformVehicles(data));
  };

  useEffect(() => {
    fetchVehicles();
  }, [searchTerm, filters]);

  // ... resto do componente
};
```

---

## Buscar Concessionárias

### Exemplo: Página Concessionárias

```typescript
const Dealerships: React.FC = () => {
  const [dealerships, setDealerships] = useState<Dealership[]>([]);
  const [userLocation, setUserLocation] = useState({ lat: -23.550520, lng: -46.633308 });

  const fetchDealerships = async () => {
    const { data, error } = await supabase
      .from('dealerships')
      .select('*')
      .order('name');

    if (error) {
      console.error(error);
      return;
    }

    // Calcular distância
    const dealershipsWithDistance = data.map(d => ({
      ...d,
      distance: calculateDistance(
        userLocation.lat,
        userLocation.lng,
        d.latitude,
        d.longitude
      ),
    }));

    // Ordenar por distância
    dealershipsWithDistance.sort((a, b) => a.distance - b.distance);

    setDealerships(dealershipsWithDistance);
  };

  useEffect(() => {
    // Obter localização do usuário
    if ('geolocation' in navigator) {
      navigator.geolocation.getCurrentPosition(
        (position) => {
          setUserLocation({
            lat: position.coords.latitude,
            lng: position.coords.longitude,
          });
        },
        (error) => {
          console.log('Geolocation error:', error);
          // Usar localização padrão (São Paulo)
        }
      );
    }

    fetchDealerships();
  }, [userLocation]);

  // ... resto do componente
};
```

---

## Buscar Peças

### Exemplo: Página Peças

```typescript
const Parts: React.FC = () => {
  const [parts, setParts] = useState<Part[]>([]);

  const fetchParts = async () => {
    const { data, error } = await supabase
      .from('parts')
      .select('*')
      .gt('stock', 0) // Apenas peças em estoque
      .order('name');

    if (error) {
      console.error(error);
      toast.error('Erro ao carregar peças');
      return;
    }

    setParts(data);
  };

  useEffect(() => {
    fetchParts();
  }, []);

  // ... resto do componente
};
```

---

## Criar Pedido

### Exemplo: Finalizar Compra

```typescript
const Checkout: React.FC = () => {
  const { user } = useAuth();
  const [selectedVehicle, setSelectedVehicle] = useState<Vehicle | null>(null);

  const handleCreateOrder = async (orderData: {
    payment_method: string;
    down_payment: number;
    installments: number;
  }) => {
    if (!user || !selectedVehicle) return;

    try {
      const { data, error } = await supabase
        .from('orders')
        .insert({
          user_id: user.id,
          vehicle_id: selectedVehicle.id,
          payment_method: orderData.payment_method,
          total_amount: selectedVehicle.price,
          down_payment: orderData.down_payment,
          financed_amount: selectedVehicle.price - orderData.down_payment,
          installments: orderData.installments,
          status: 'pending',
        })
        .select()
        .single();

      if (error) throw error;

      toast.success('Pedido criado com sucesso!');
      
      // Atualizar status do veículo
      await supabase
        .from('vehicles')
        .update({ status: 'reserved' })
        .eq('id', selectedVehicle.id);

      // Redirecionar
      navigate('/pedidos/' + data.id);
    } catch (error) {
      console.error(error);
      toast.error('Erro ao criar pedido');
    }
  };

  // ... resto do componente
};
```

---

## Upload de Imagens

### Exemplo: Upload de Imagem de Veículo

```typescript
const UploadVehicleImage: React.FC = () => {
  const [uploading, setUploading] = useState(false);

  const handleUpload = async (file: File, vehicleId: string) => {
    try {
      setUploading(true);

      // Gerar nome único
      const fileExt = file.name.split('.').pop();
      const fileName = `${vehicleId}-${Date.now()}.${fileExt}`;
      const filePath = `vehicles/${fileName}`;

      // Upload
      const { error: uploadError } = await supabase.storage
        .from('vehicle-images')
        .upload(filePath, file);

      if (uploadError) throw uploadError;

      // Obter URL pública
      const { data } = supabase.storage
        .from('vehicle-images')
        .getPublicUrl(filePath);

      // Atualizar veículo
      const { error: updateError } = await supabase
        .from('vehicles')
        .update({ image_url: data.publicUrl })
        .eq('id', vehicleId);

      if (updateError) throw updateError;

      toast.success('Imagem enviada com sucesso!');
      return data.publicUrl;
    } catch (error) {
      console.error(error);
      toast.error('Erro ao enviar imagem');
    } finally {
      setUploading(false);
    }
  };

  // ... resto do componente
};
```

---

## Realtime

### Exemplo: Atualizar lista de veículos em tempo real

```typescript
const VehicleList: React.FC = () => {
  const [vehicles, setVehicles] = useState<Vehicle[]>([]);

  useEffect(() => {
    // Buscar inicial
    fetchVehicles();

    // Configurar subscription
    const subscription = supabase
      .channel('vehicles-channel')
      .on(
        'postgres_changes',
        {
          event: '*',
          schema: 'public',
          table: 'vehicles',
        },
        (payload) => {
          console.log('Change received!', payload);
          
          if (payload.eventType === 'INSERT') {
            setVehicles(prev => [transformVehicle(payload.new), ...prev]);
          } else if (payload.eventType === 'UPDATE') {
            setVehicles(prev =>
              prev.map(v => 
                v.id === payload.new.id ? transformVehicle(payload.new) : v
              )
            );
          } else if (payload.eventType === 'DELETE') {
            setVehicles(prev => prev.filter(v => v.id !== payload.old.id));
          }
        }
      )
      .subscribe();

    // Cleanup
    return () => {
      subscription.unsubscribe();
    };
  }, []);

  // ... resto do componente
};
```

---

## Hooks Customizados

### Hook para Buscar Veículos

Crie `src/hooks/useVehicles.ts`:

```typescript
import { useState, useEffect } from 'react';
import { supabase } from '../lib/supabase';
import { Vehicle } from '../types';
import { toast } from 'sonner';

export const useVehicles = (type?: 'car' | 'motorcycle') => {
  const [vehicles, setVehicles] = useState<Vehicle[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  const fetchVehicles = async () => {
    try {
      setLoading(true);
      setError(null);

      let query = supabase
        .from('vehicles')
        .select(`
          *,
          dealerships (
            id,
            name,
            latitude,
            longitude
          )
        `)
        .eq('status', 'available');

      if (type) {
        query = query.eq('type', type);
      }

      const { data, error } = await query.order('created_at', { ascending: false });

      if (error) throw error;

      setVehicles(transformVehicles(data));
    } catch (err) {
      setError(err as Error);
      toast.error('Erro ao carregar veículos');
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    fetchVehicles();
  }, [type]);

  const refetch = () => fetchVehicles();

  return { vehicles, loading, error, refetch };
};
```

### Uso:

```typescript
const Automobiles: React.FC = () => {
  const { vehicles, loading, error, refetch } = useVehicles('car');

  if (loading) return <div>Carregando...</div>;
  if (error) return <div>Erro: {error.message}</div>;

  return (
    <div>
      {vehicles.map(vehicle => (
        <VehicleCard key={vehicle.id} vehicle={vehicle} />
      ))}
    </div>
  );
};
```

---

## Funções de Edge (Serverless)

Para lógica de backend, crie Edge Functions no Supabase:

### Exemplo: Enviar E-mail de Confirmação

```typescript
// supabase/functions/send-confirmation-email/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts';

serve(async (req) => {
  const { orderId, userEmail } = await req.json();

  // Lógica para enviar e-mail
  // Usando SendGrid, Resend, etc.

  return new Response(
    JSON.stringify({ success: true }),
    { headers: { 'Content-Type': 'application/json' } },
  );
});
```

---

## Dicas de Performance

### 1. Pagination

```typescript
const fetchVehiclesPaginated = async (page: number, perPage: number = 12) => {
  const from = page * perPage;
  const to = from + perPage - 1;

  const { data, error, count } = await supabase
    .from('vehicles')
    .select('*', { count: 'exact' })
    .range(from, to);

  return { data, totalPages: Math.ceil((count || 0) / perPage) };
};
```

### 2. Caching

```typescript
// Usar React Query ou SWR
import { useQuery } from '@tanstack/react-query';

const useVehicles = () => {
  return useQuery(['vehicles'], async () => {
    const { data } = await supabase.from('vehicles').select('*');
    return data;
  }, {
    staleTime: 5 * 60 * 1000, // 5 minutos
  });
};
```

### 3. Lazy Loading de Imagens

```typescript
<img
  src={vehicle.image_url}
  alt={vehicle.name}
  loading="lazy"
  className="w-full h-full object-cover"
/>
```

---

## Segurança

### Row Level Security (RLS)

Sempre ative RLS nas tabelas:

```sql
-- Exemplo: Apenas o dono pode ver seus pedidos
create policy "Users can view own orders"
  on orders for select
  using ( auth.uid() = user_id );

-- Exemplo: Todos podem ver veículos disponíveis
create policy "Anyone can view available vehicles"
  on vehicles for select
  using ( status = 'available' );
```

---

## Próximos Passos

1. Implemente os hooks customizados
2. Substitua dados mockados gradualmente
3. Configure RLS adequadamente
4. Implemente paginação
5. Adicione cache
6. Configure Edge Functions para processamento de pagamento
7. Implemente sistema de notificações

---

✅ Com essas integrações, seu app estará 100% conectado ao Supabase!
